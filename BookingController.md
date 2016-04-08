using CityFleet.Booking.Base;
using CityFleet.Domain.Abstract;
using CityFleet.Models;
using CityFleet.Models.Common;
using CityFleet.Models.Constants;
using CityFleet.Models.Entities;
using CityFleet.Models.Enums;
using CityFleet.Models.Trip;
using CityFleet.Models.UserProfile;
using Newtonsoft.Json;
using Orchard.DisplayManagement;
using Orchard.Logging;
using Orchard.Mvc;
using Orchard.Themes;
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using System.Web.Mvc;

namespace CityFleet.Booking.Controllers {
    [HandleError, Themed]
    //[OrchardSuppressDependency("Orchard.Users.Controllers.AccountController")]
    public class BookingController : BaseController {

        private readonly IGazetteerDomainService _gazetteerDomainService;
        private readonly ITripDomainService _tripDomainService;
        private readonly IUserProfileDomainService _userProfileDomainService;
        private readonly IHttpContextAccessor _httpContextAccessor;
        private readonly dynamic _shapeFactory;

        public BookingController(IGazetteerDomainService gazetteerDomainService,
            ITripDomainService tripDomainService, IShapeFactory shapeFactory,
            IUserProfileDomainService userProfileDomainService,
            IHttpContextAccessor httpContextAccessor) {
            _gazetteerDomainService = gazetteerDomainService;
            _tripDomainService = tripDomainService;
            _userProfileDomainService = userProfileDomainService;
            _httpContextAccessor = httpContextAccessor;
            _shapeFactory = shapeFactory;
        }

        public DateTime PastStartMinTime {
            get {
                DateTime tempDate = DateTime.Now.AddMonths(-3);
                return new DateTime(tempDate.Year, tempDate.Month, tempDate.Day, 0, 0, 0);

            }
        }

        public DateTime PastEndMaxTime {
            get {
                DateTime tempDate = DateTime.Now.AddDays(-1);
                return new DateTime(tempDate.Year, tempDate.Month, tempDate.Day, 23, 59, 59);
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult SearchForStationOrAirport(string Name, bool IsStation) {
            try {
                var response = _gazetteerDomainService.ByStationOrAirport(Name, IsStation);
                return Json(new { addressResponse = response.Address, Status = response.StatusReply }, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult GetBookingQuestions(bool isNewBooking, List<BookingQuestionAnswers> questionsToRender) {
            Logger.Fatal("Request {0} Recevied at {1}", Request.RawUrl, DateTime.Now.ToString("dd-MMM-yyyy HH:mm:ss"));
            try {
                BookingQuestions objreturn = _tripDomainService.GetBookingQuestions();
                TempData["BookingQuestion"] = objreturn;
                TempData.Keep("BookingQuestion");
                ViewBag.IsNewBooking = isNewBooking;
                if (questionsToRender == null || (questionsToRender.Count == 1 && questionsToRender[0] == null))
                    ViewBag.QuestionsToRender = objreturn.InitialQuestionIds.ToArray<int>();
                else
                    ViewBag.QuestionsToRender = questionsToRender.Where(ans => ans != null).Select(x => x.QuestionId).ToArray<int>();
                Logger.Fatal("Response {0} Returned at {1}", Request.RawUrl, DateTime.Now.ToString("dd-MMM-yyyy HH:mm:ss"));
                return PartialView(objreturn);
            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult ValidateBookingQuestion(int UserQuestionId, string QuestionAnswer, bool isNewBooking) {
            try {
                ViewBag.IsNewBooking = isNewBooking;
                ValidateBookingQuestionResponse objreturn = _tripDomainService.TripValidateQuestion(UserQuestionId, QuestionAnswer);
                BookingQuestions objbkingQuest = new BookingQuestions();
                if (objreturn.Status.StatusType.ToLower() == "ok") {
                    var objBkQuest = (BookingQuestions)TempData["BookingQuestion"];
                    TempData.Keep("BookingQuestion");
                    if (objreturn.NextQuestionId > 0 && !objBkQuest.InitialQuestionIds.Contains(objreturn.NextQuestionId)) {
                        if (objBkQuest != null) {
                            var objAnotherQuest = (from t in objBkQuest.Questions.ToList()
                                                   where t.QuestionId == Convert.ToInt32(objreturn.NextQuestionId)
                                                   select t).ToList();

                            objbkingQuest.Questions = objAnotherQuest;

                        }
                        return PartialView("GetBookingQuestions", objbkingQuest);
                    }
                    else {
                        return Json(new { objreturn }, JsonRequestBehavior.AllowGet);
                    }
                }
                else {
                    return Json(new { objreturn }, JsonRequestBehavior.AllowGet);
                }
            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult BookingConfirmation(string ReferenceNo, string accountNo, string geminiChoice, string message) {
            ViewBag.ReferenceNumber = ReferenceNo;
            ViewBag.AccountNo = accountNo;
            ViewBag.GeminiChoice = geminiChoice;
            ViewBag.IsModify = (message.ToUpper() == "M" ? true : false);
            GetTripItem AddTripDataItems = JsonConvert.DeserializeObject<GetTripItem>(TempData["AddTripDataItems"].ToString());
            return PartialView(AddTripDataItems);
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult SaveBookingTrip(string TripDataItems, string tripRefOfOutwardJourney) {
            Logger.Fatal("Request {0} Received at {1}", Request.RawUrl, DateTime.Now.ToString("dd-MMM-yyyy HH:mm:ss"));
            try {
                if (!string.IsNullOrEmpty(TripDataItems)) {
                    AddTripDataItem AddTripDataItems = new System.Web.Script.Serialization.JavaScriptSerializer().Deserialize<AddTripDataItem>(TripDataItems);
                    var addTripResponse = _tripDomainService.Trip(AddTripDataItems, tripRefOfOutwardJourney, false);

                    if (addTripResponse.Status.Errors == null && addTripResponse.Status.StatusType.ToLower() != "error") {
                        AcknowledgeTripResponse ackTripResponse = null;
                        List<string> tripRefNos = new List<string>();
                        var status = addTripResponse.Status;
                        if (addTripResponse.Trips != null && addTripResponse.Trips.Count > 0) {
                            for (int iTrip = 0; iTrip < addTripResponse.Trips.Count; iTrip++) {
                                tripRefNos.Add(addTripResponse.Trips[iTrip].TripReference);
                            }
                            //if (addTripResponse.IsAckRequired)
                            ackTripResponse = _tripDomainService.AcknowledgeTrip(tripRefNos);
                            status = ackTripResponse.Status;
                        }

                        string responseText = "F";
                        //StatusReply status = null;
                        if (ackTripResponse != null && status.StatusType.ToLower() != "fail") {
                            responseText = "S";
                            var tripBooked = _tripDomainService.GetTrip(tripRefNos[0]);

                            // TO DO For booking question
                            BookingQuestions questions = _tripDomainService.GetBookingQuestions();
                            tripBooked.Trip.BookingQuestionAnswer = new List<string>();
                            if (tripBooked.Trip.BookingQuestionAnswers != null && tripBooked.Trip.BookingQuestionAnswers.Count > 0) {
                                foreach (var item in tripBooked.Trip.BookingQuestionAnswers) {
                                    CityFleet.Models.Questions q = questions.Questions.Where(i => i.QuestionId == item.QuestionId).SingleOrDefault();
                                    string questionAndAnswer = string.Format("{0} : {1}", q.QuestionPrompt, item.Answer);
                                    tripBooked.Trip.BookingQuestionAnswer.Add(questionAndAnswer);
                                }
                            }

                            if (tripBooked == null && tripBooked.Status.StatusType.ToLower() == "fail") {
                                responseText = "F";
                                status = tripBooked.Status;
                            }
                            else {
                                TempData["AddTripDataItems"] = JsonConvert.SerializeObject(tripBooked.Trip);
                                responseText = "S";
                                TempData.Keep("AddTripDataItems");
                            }
                        }
                        else {
                            responseText = "F";
                        }
                        string ReferenceNumber = "";
                        if (addTripResponse.Trips != null)
                            ReferenceNumber = string.Join(",", addTripResponse.Trips.Select(all => all.TripReference).ToArray());

                        var objreturnVal = new {
                            returnMsg = responseText,
                            returnVal = ReferenceNumber,
                            Status = status,
                            ReturnJourneyQuestion = addTripResponse.ReturnJourneyQuestion
                        };
                        Logger.Fatal("Response {0} Received at {1}", Request.RawUrl, DateTime.Now.ToString("dd-MMM-yyyy HH:mm:ss"));
                        return Json(objreturnVal, JsonRequestBehavior.AllowGet);
                    }
                    else {
                        var objreturnVal = new {
                            returnMsg = "F",
                            returnVal = "",
                            Status = addTripResponse.Status
                        };
                        Logger.Fatal("Response {0} Received at {1}", Request.RawUrl, DateTime.Now.ToString("dd-MMM-yyyy HH:mm:ss"));
                        return Json(objreturnVal, JsonRequestBehavior.AllowGet);
                    }
                }
            }
            catch (Exception ex) {
                Logger.Error(ex, ex.Message);
            }
            return null;
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult GetDriverNoteRequest() {
            try {
                var objreturn = _tripDomainService.DriverNote();
                return Json(objreturn, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpGet]
        [ValidateAntiForgeryToken]
        public ActionResult ManageBooking() {
            return View();
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult SearchByAddress(string SearchString) {
            try {
                if (SearchString.Contains('~')) {
                    string priority = SearchString.Split('~')[1];
                    var response = _gazetteerDomainService.ByAddress(SearchString.Split('~')[0]);
                    var priortyAddresses = response.Address.Where(items => items.PostTown.ToUpper() == priority.ToUpper()).Select(x => x).ToList();
                    var addresses = response.Address.Where(items => items.PostTown.ToUpper() != priority.ToUpper()).Select(x => x).ToList();
                    var priorityPartials = response.PartialMatch.Where(item => item.ToUpper().Contains(", " + priority.ToUpper() + ",")).Select(x => x).ToList();
                    var partials = response.PartialMatch.Where(item => !item.ToUpper().Contains(", " + priority.ToUpper() + ",")).Select(x => x).ToList();
                    return Json(new { addressResponse = priortyAddresses, partialMatches = priorityPartials, _addressResponse = addresses, _partialMatches = partials, Status = response.StatusReply }, JsonRequestBehavior.AllowGet);
                }
                else {
                    var response = _gazetteerDomainService.ByAddress(SearchString);

                    return Json(new { addressResponse = response.Address, partialMatches = response.PartialMatch, Status = response.StatusReply }, JsonRequestBehavior.AllowGet);
                }
            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public async Task<JsonResult> ContactsAddresses(int geminiChoice, int tripCodeId, string action, string refNo) {
            try {

                if (refNo.Contains(","))
                    refNo = refNo.Split(',')[0];

                Logger.Debug("Fetching Airports Started");
                var airports = _gazetteerDomainService.ByStationOrAirportAsync("", false);

                Logger.Information("Fetching Stations Started");
                var stations = _gazetteerDomainService.MainLineStationsAsync();

                var gemChoice = (GeminiChoice)System.Enum.Parse(typeof(GeminiChoice), geminiChoice.ToString());

                Logger.Information("Fetching Contacts Started");
                var contacts = _userProfileDomainService.FindUserProfileTelephoneNumbersAsync(new ProfileTelephoneNumberCriteria() {
                    Name = "",
                    PageOffset = 0,
                    PageSize = 0
                });

                await airports;
                Logger.Debug("Fetching Airports Completed");
                await stations;
                Logger.Information("Fetching Stations Completed");
                await contacts;
                Logger.Information("Fetching Contacts Completed");

                var global = new {
                    airports = (airports.Result != null ? airports.Result.Address : null),
                    stations = (stations.Result != null ? stations.Result.Address : null),
                    contacts = (contacts.Result != null ? contacts.Result.Items : null),
                    Status = airports.Result.StatusReply
                };
                Logger.Information("Response returned");
                return Json(new { global }, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                Logger.Error(ex, "GetBookingPageData");
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult GetFavouriteAddresses() {
            try {
                Logger.Information("Fetching Favourites Started");
                var favourites = _tripDomainService.TripProfileAddressTags((new ProfileAddressCriteria() { Name = "", PageOffset = 0, PageSize = 0 }));

                Logger.Information("Fetching Favourites Completed");
                var global = new {
                    favourites = ((favourites != null && favourites.Items != null) ? favourites.Items.Select(x => x).ToList<AddressTags>() : null),
                    Status = favourites.Status
                };
                Logger.Information("Response returned");
                return Json(new { global }, JsonRequestBehavior.DenyGet);
            }
            catch (Exception ex) {
                Logger.Error(ex, "GetBookingPageData");
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult GetPastAddresses() {
            try {
                Logger.Information("Fetching Past Started");
                var past = _tripDomainService.GetMyRecentJourneyAddresses(2);
                List<CityFleet.Models.Entities.AddressItem> allPastAddresses = null;

                if (past != null && past.Trips != null && past.Trips.Count > 0) {
                    allPastAddresses = past.Trips.Select(x => x.DestinationAddressItem).ToList();
                    allPastAddresses.AddRange(past.Trips.Select(x => x.PickupAddressItem).ToList());
                }
                Logger.Information("Fetching Past Completed");

                var global = new {
                    Status = past.Status,
                    past = allPastAddresses
                };
                Logger.Information("Response returned");
                return Json(new { global }, JsonRequestBehavior.DenyGet);
            }
            catch (Exception ex) {
                Logger.Error(ex, ex.Message);
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public async Task<JsonResult> GetFavouritePastAddresses() {
            try {
                Logger.Information("Fetching Favourites Started");
                var favourites = _tripDomainService.TripProfileAddressTagsAsync((new ProfileAddressCriteria() { Name = "", PageOffset = 0, PageSize = 0 }));

                Logger.Information("Fetching Past Started");
                var past = _tripDomainService.GetMyRecentJourneyAddresses(2);
                List<CityFleet.Models.Entities.AddressItem> allPastAddresses = null;

                if (past != null && past.Trips != null && past.Trips.Count > 0) {
                    allPastAddresses = past.Trips.Select(x => x.DestinationAddressItem).ToList();
                    allPastAddresses.AddRange(past.Trips.Select(x => x.PickupAddressItem).ToList());
                }
                Logger.Information("Fetching Past Completed");

                await favourites;
                Logger.Information("Fetching Favourites Completed");
                var global = new {
                    favourites = ((favourites != null && favourites.Result.Items != null) ? favourites.Result.Items.Select(x => x).ToList<AddressTags>() : null),
                    Status = favourites.Status,
                    past = allPastAddresses
                };
                Logger.Information("Response returned");
                return Json(new { global }, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                Logger.Error(ex, "GetBookingPageData");
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public async Task<JsonResult> GetRulesAndInitTrip(int geminiChoice, int tripCodeId, string action, string refNo) {
            try {
                var userData = (Hashtable)_httpContextAccessor.Current().Session[SiteConstants.SessionNames.SITE_USER];
                userData[SiteConstants.UserSessionVariablesNames.GEMINI_CHOICE] = geminiChoice;

                if (refNo.Contains(","))
                    refNo = refNo.Split(',')[0];

                var gemChoice = (GeminiChoice)System.Enum.Parse(typeof(GeminiChoice), geminiChoice.ToString());

                dynamic initTripResponse = null;
                dynamic booking = null;
                //AddressItem pickupAddress, destinationAddress;

                if (string.IsNullOrEmpty(action) || action == "NW" || action == "FV") {
                    booking = new AddTripDataItem();
                    initTripResponse = _tripDomainService.InitialiseTripItemByAccountAsync(gemChoice, tripCodeId);
                }
                else if (action == "AM") {
                    booking = new ModifyTripDataItem();
                    initTripResponse = _tripDomainService.GetTripAsync(refNo);
                }
                else if (action == "RT") {
                    booking = new AddTripDataItem();
                    initTripResponse = _tripDomainService.InitialiseTripItemByTripAsync(refNo, BookingChannelFlags.Web, InitialiseByTripType.ReturnTrip);
                }
                else if (action == "RP") {
                    booking = new AddTripDataItem();
                    initTripResponse = _tripDomainService.InitialiseTripItemByTripAsync(refNo, BookingChannelFlags.Web, InitialiseByTripType.Rebooking);
                }
                //else 
                GetProfileAddressResponse pickupAddress = null, destinationAddress = null;
                if (action == "FV") {
                    var accountNo = userData[SiteConstants.UserSessionVariablesNames.ACCOUNT_NUMBER];
                    pickupAddress = _userProfileDomainService.GetProfileAddress(Int32.Parse(TempData["PickupAddressId"].ToString()), TempData["PickupAddressName"].ToString(), accountNo.ToString());
                    destinationAddress = _userProfileDomainService.GetProfileAddress(Int32.Parse(TempData["DestinationAddressId"].ToString()), TempData["DestinationAddressName"].ToString(), accountNo.ToString());
                }
                Logger.Information("Fetching Initialise Trip");

                booking.NotificationSelectionChanges = new List<TripNotificationSelectionItem>();
                booking.BookingQuestionAnswers = new List<BookingQuestionAnswers>();
                booking.JourneyNodes = new JourneyNodesItem();
                booking.JourneyNodes.AdditionalStops = new List<CityFleet.Models.Entities.AddressItem>();
                booking.BookingOptions = new List<BookingOptions>();
                booking.PreAllocation = new PreAllocationItem();
                Logger.Information("Empty booking object created");

                AsDirectedResponse asDirectedResponse = null;// _tripDomainService.GetAsDirectedAddress();
                AddressItem asDirected = null;
                if (asDirectedResponse == null || asDirectedResponse.AddressAsDirect == null) {
                    asDirected = new CityFleet.Models.Entities.AddressItem() {
                        Organisation = null,
                        SubBuildingName = null,
                        BuildingName = null,
                        BuildingNumber = null,
                        DependentThoroughfare = null,
                        Thoroughfare = null,
                        DoubleDependentLocality = null,
                        DependentLocality = null,
                        County = null,
                        Country = null,
                        PostTown = "As Directed",
                        PostCode = null,
                        OSEasting = null,
                        OSNorthing = null,
                        Latitude = null,
                        Longitude = null,
                        AddressCategory = "None",
                        Status = AddressStatusType.AsDirectedAddress,
                        AddressKey = null,
                        IsProfileAddress = false,
                        AddressNotes = null,
                        FlightItem = null,
                        AddressToDisplay = "As Directed"
                    };
                    Logger.Information("As Directed address object created");
                }
                else
                    asDirected = asDirectedResponse.AddressAsDirect;

                await initTripResponse;

                GetTripItem initTrip = (initTripResponse.Result != null ? initTripResponse.Result.Trip : null);

                var rta = DateTime.Now;
                int currentCustomProductId = 0;
                if (!string.IsNullOrEmpty(action) && action != "FV") {
                    rta = initTrip.RtaLocalDate;
                    currentCustomProductId = initTrip.CustomProductId;
                }

                Logger.Information("Retrieving: AccountBookingRules");
                var accountBookingRules = _tripDomainService.AccountBookingRulesAsync(rta, currentCustomProductId, BookingChannelFlags.Web);
                await accountBookingRules;
                Logger.Information("Retrieved: AccountBookingRules");

                if (accountBookingRules.Result != null && accountBookingRules.Result.AccountBookingRules != null)
                    accountBookingRules.Result.AccountBookingRules.SetValidationFlagsJson();

                if (string.IsNullOrEmpty(action) || action == "FV") {
                    if (initTrip == null) initTrip = new GetTripItem();
                    if (initTrip.JourneyNodes == null) initTrip.JourneyNodes = new JourneyNodesItem();

                    if (pickupAddress != null && pickupAddress.Item != null && pickupAddress.Item.Address != null)
                        initTrip.JourneyNodes.PickupAddress = pickupAddress.Item.Address;

                    if (destinationAddress != null && destinationAddress.Item != null && destinationAddress.Item.Address != null)
                        initTrip.JourneyNodes.DestinationAddress = destinationAddress.Item.Address;
                }
                //else if (action == "RT" || action == "RP") {
                //    var date = initTrip.RtaLocalDate.Date;
                //    if (date < DateTime.Now.Date) {
                //        initTrip.RtaLocal = null;
                //    }
                //}
                Logger.Information("BookingRules, InitTrip Fetched");
                var global = new {
                    booking = booking,
                    accountBookingRules = (accountBookingRules.Result != null ? accountBookingRules.Result.AccountBookingRules : null),
                    initTrip = initTrip,
                    asDirected = asDirected
                };
                Logger.Information("Creating Response Object");
                return Json(new { global }, JsonRequestBehavior.DenyGet);
            }
            catch (Exception ex) {
                Logger.Error(ex, "GetRulesAndInitTrip");
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public async Task<JsonResult> GetQuoteMileage(string accountNumber, string tripReference, DateTime rtaLocal, bool isAsap, int travellingPassengers, int tripCodeId, int customProductId, JourneyNodesItem journeyNodes) {
            try {
                var quote = await _tripDomainService.CustomProductTripQuote(journeyNodes, accountNumber, BookingChannelFlags.Web, tripReference, rtaLocal, isAsap, travellingPassengers, tripCodeId, customProductId);
                return Json(quote, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                Logger.Fatal(ex, "GetQuoteMileage");
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult GetAccountBookingChoices(string accountNumber) {
            try {
                var userData = (Hashtable)_httpContextAccessor.Current().Session[SiteConstants.SessionNames.SITE_USER];
                userData[SiteConstants.UserSessionVariablesNames.ACCOUNT_NUMBER] = accountNumber;
                var bookingChoice = _tripDomainService.AccountBookingChoices();
                var geminiChoice = 0;
                if (bookingChoice.BookingChoice == BookingChoice.AccountBookings) {
                    geminiChoice = 0;
                }
                else if (bookingChoice.BookingChoice == BookingChoice.CorporateBookingOnly) {
                    geminiChoice = 2;
                }
                else if (bookingChoice.BookingChoice == BookingChoice.PersonalBookingOnly) {
                    geminiChoice = 1;
                }
                userData[SiteConstants.UserSessionVariablesNames.BOOKING_CHOICE] = bookingChoice.BookingChoice;
                return Json(new { bookingChoice = bookingChoice.BookingChoice, geminiChoice = geminiChoice, Status = bookingChoice.Status }, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                Logger.Fatal(ex, "GetAccountBookingChoices");
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult AddFavouriteContact(string txtPassengerName, string txtPassengerPhone, string txtPassengerEmail, string tilteForContact) {
            try {
                ProfileTelephoneNumberItem profileTelephoneNumberItemReqObj = new ProfileTelephoneNumberItem() {
                    PassengerName = txtPassengerName,
                    TelephoneNumber = txtPassengerPhone,
                    EmailAddress = txtPassengerEmail,
                    Name = tilteForContact
                };
                var objreturn = _userProfileDomainService.AddUserProfileTelephoneNumber(profileTelephoneNumberItemReqObj);
                return Json(objreturn, JsonRequestBehavior.AllowGet);

            }
            catch (Exception ex) {
                throw ex;
            }
        }

        // To Do
        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult AddJournyToFavourite(string tripReference, string pickupProfileAddress, string destinationProfileAddress) {
            try {
                CreateProfileAddressJourneyFromTripResponse profileAddresJourneyData = _userProfileDomainService.CreateProfileAddressJourneyFromTrip(tripReference, pickupProfileAddress, destinationProfileAddress);
                return Json(profileAddresJourneyData, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpGet]
        [Authorize]
        public ActionResult AmendBooking() {
            return Redirect("/booking");
        }

        [HttpGet]
        [Authorize]
        public ActionResult ReturnBooking() {
            return Redirect("/booking");
        }

        [HttpGet]
        [Authorize]
        public ActionResult RepeatBooking() {
            return Redirect("/booking");
        }

        private dynamic CreateBookingShape(string accountNo) {
            var sessionHashTable = ((Hashtable)_httpContextAccessor.Current().Session[SiteConstants.SessionNames.SITE_USER]);
            sessionHashTable[SiteConstants.UserSessionVariablesNames.ACCOUNT_NUMBER] = accountNo;
            var bookingChoice = Convert.ToInt32(sessionHashTable[SiteConstants.UserSessionVariablesNames.BOOKING_CHOICE]);
            var userIdentity = (UserIdentityType)(sessionHashTable[SiteConstants.UserSessionVariablesNames.USER_IDENTITY_TYPE]);
            var userType = (int)userIdentity;
            var userPermissions = (string)(sessionHashTable[SiteConstants.UserSessionVariablesNames.USER_PERMISSIONS]);
            dynamic accounts = (List<Accounts>)(sessionHashTable[SiteConstants.UserSessionVariablesNames.ACCOUNT_BOOKERS]);
            var model = _shapeFactory.Create(
                BookingChoice: bookingChoice,
                UserType: userType,
                UserPermissions: userPermissions,
                AccountNo: accountNo,
                Accounts: accounts
            );
            return model;
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ViewResult AmendBooking(string bookingReference, string accountNo, string geminiChoice, string bookedTime) {
            var model = CreateBookingShape(accountNo);
            ViewBag.Action = "AM";
            ViewBag.ReferenceNumber = bookingReference;
            ViewBag.AccountNo = accountNo;
            ViewBag.GeminiChoice = geminiChoice;
            ViewBag.BookedTime = bookedTime;
            //For Taxiuser
            var sessionHashTable = ((Hashtable)Session[SiteConstants.SessionNames.SITE_USER]);
            var userIdentityType = (UserIdentityType)(sessionHashTable[SiteConstants.UserSessionVariablesNames.BRAND_TYPE]);
            ViewBag.IsTaxiUser = false;
            if (userIdentityType == UserIdentityType.TaxiCard)
                ViewBag.IsTaxiUser =true;

            return View("Parts_Booking", model);
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ViewResult ReturnBooking(string bookingReference, string accountNo, string geminiChoice, string bookedTime) {
            var model = CreateBookingShape(accountNo);
            ViewBag.Action = "RT";
            ViewBag.ReferenceNumber = bookingReference;
            ViewBag.AccountNo = accountNo;
            ViewBag.GeminiChoice = geminiChoice;
            ViewBag.BookedTime = bookedTime;
            return View("Parts_Booking", model);
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ViewResult RepeatBooking(string bookingReference, string accountNo, string geminiChoice, string bookedTime) {
            var model = CreateBookingShape(accountNo);
            ViewBag.Action = "RP";
            ViewBag.ReferenceNumber = bookingReference;
            ViewBag.AccountNo = accountNo;
            ViewBag.GeminiChoice = geminiChoice;
            ViewBag.BookedTime = bookedTime;
            return View("Parts_Booking", model);
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public void Booking(string bookingReference, string accountNo, string geminiChoice, string bookedTime) {
            var userData = (Hashtable)_httpContextAccessor.Current().Session[SiteConstants.SessionNames.SITE_USER];
            userData[SiteConstants.UserSessionVariablesNames.ACCOUNT_NUMBER] = accountNo;
            ViewBag.Action = "NW";
            ViewBag.ReferenceNumber = bookingReference;
            ViewBag.AccountNo = accountNo;
            ViewBag.GeminiChoice = geminiChoice;
            ViewBag.BookedTime = bookedTime;
            //return View("Parts_Booking");
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult AddFavouriteAddress(string title, CityFleet.Models.Entities.AddressItem addressItem) {
            try {
                ProfileAddressItem profileAddressItem = new ProfileAddressItem() {
                    Address = addressItem,
                    ItemId = 0,
                    Name = title
                };
                var response = _userProfileDomainService.AddUserProfileAddress(profileAddressItem);
                return Json(response, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult SelectJourney(int maxResult) {
            try {
                FindMyTripsCriteria findMyTripsCriteria = new FindMyTripsCriteria() {
                    MaxResults = (uint)maxResult,
                    //MaxResults = 0,
                    SearchStartTimeLocal = PastStartMinTime,
                    SearchEndTimeLocal = PastEndMaxTime,
                    IsBookedTime = false,
                    IsRtaTime = true,
                    SortField = TripSortField.RequiredTimeOfArrival,
                    SortOrder = TripSortOrder.Descending,
                    VehicleTrackingTripsOnly = false
                };
                var findMyTripResponse = _tripDomainService.FindMyTrips(findMyTripsCriteria);

                if (findMyTripResponse != null && findMyTripResponse.FindMyTripItem != null && findMyTripResponse.FindMyTripItem.Count > 0) {
                    return Json(findMyTripResponse, JsonRequestBehavior.AllowGet);
                }
                return this.Json(string.Empty);

            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult FavouriteJourney(int maxResult) {
            try {
                var criteria = new ProfileAddressJourneyCriteria() {
                    Name = "",
                    PageOffset = 0,
                    PageSize = maxResult
                };
                FindProfileAddressJourneyNamesResponse response = _userProfileDomainService.FindProfileAddressJourneyNames(criteria);
                List<ProfileAddressDisplayItem> userJournies = null;
                if (response != null && response.Items.Count > 0) {
                    userJournies = response.Items == null ? null : response.Items.OrderBy(x => x.DisplayName).ToList();
                    return Json(userJournies);
                }
                return this.Json(string.Empty);
            }
            catch (Exception ex) {
                throw ex;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult AmendTrip(ModifyTripDataItem currentTrip) {
            Logger.Fatal("Request {0} Received at {1}", Request.RawUrl, DateTime.Now.ToString("dd-MMM-yyyy HH:mm:ss"));
            try {
                if (currentTrip != null) {
                    if (currentTrip.JourneyNodes.AdditionalStops != null) {
                        foreach (var address in currentTrip.JourneyNodes.AdditionalStops) {
                            if (address.FlightItem == null)
                                address.FlightItem = new CityFleet.Models.Entities.FlightInfo();
                        }
                    }

                    var objreturn = _tripDomainService.ModifyTrip(currentTrip);

                    string responseText = "F";
                    StatusReply status = null;
                    if ((objreturn.Status.Errors == null || objreturn.Status.Errors.Count == 0) && objreturn.Status.StatusType.ToLower() != "error") {
                        responseText = "M";
                        var tripBooked = _tripDomainService.GetTrip(currentTrip.TripReference);
                        // TO DO For booking question
                        BookingQuestions questions = _tripDomainService.GetBookingQuestions();
                        tripBooked.Trip.BookingQuestionAnswer = new List<string>();
                        if (tripBooked.Trip.BookingQuestionAnswers != null && tripBooked.Trip.BookingQuestionAnswers.Count > 0) {
                            foreach (var item in tripBooked.Trip.BookingQuestionAnswers) {
                                CityFleet.Models.Questions q = questions.Questions.Where(i => i.QuestionId == item.QuestionId).SingleOrDefault();
                                string questionAndAnswer = string.Format("{0} : {1}", q.QuestionPrompt, item.Answer);
                                tripBooked.Trip.BookingQuestionAnswer.Add(questionAndAnswer);
                            }
                        }
                        //end

                        if (tripBooked == null && tripBooked.Status.StatusType.ToLower() == "fail") {
                            status = tripBooked.Status;
                            responseText = "F";
                        }
                        else {
                            TempData["AddTripDataItems"] = JsonConvert.SerializeObject(tripBooked.Trip);
                            responseText = "M";
                        }
                    }
                    else {
                        status = objreturn.Status;
                        responseText = "F";
                    }
                    TempData.Keep("AddTripDataItems");
                    var objreturnVal = new {
                        returnMsg = responseText,
                        returnVal = currentTrip.TripReference,
                        Status = status
                    };
                    Logger.Fatal("Response {0} Received at {1}", Request.RawUrl, DateTime.Now.ToString("dd-MMM-yyyy HH:mm:ss"));
                    return Json(objreturnVal, JsonRequestBehavior.AllowGet);
                }
            }
            catch (Exception) {
                throw;
            }
            return null;
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult GetFlightDetails(string flightNumber, string tripRtaLocal, bool isPickupFromAirport) {
            try {
                DateTime dtTripRtaLocal = DateTimeOffset.Parse(tripRtaLocal, System.Globalization.CultureInfo.InvariantCulture).DateTime;
                var flightDetails = _tripDomainService.GetFlightDetails(flightNumber, dtTripRtaLocal, isPickupFromAirport);
                if (flightDetails.Status.StatusType == "Fail") {
                    Logger.Fatal("Flight details failed: " + flightDetails.Status.Errors.Select(x => x).First().ToString());
                }
                return Json(flightDetails, JsonRequestBehavior.DenyGet);
            }
            catch (Exception ex) {
                Logger.Fatal(ex, "GetAccountBookingChoices");
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ViewResult RepeatFavouriteJourney(string pickupAddressId, string destinationAddressId, string pickupAddressName, string destinationAddressName, string accountNumber, string geminiChoice) {
            var model = CreateBookingShape(accountNumber);
            ViewBag.Action = "FV";
            TempData["PickupAddressId"] = pickupAddressId;
            TempData["DestinationAddressId"] = destinationAddressId;
            TempData["PickupAddressName"] = pickupAddressName;
            TempData["DestinationAddressName"] = destinationAddressName;
            ViewBag.GeminiChoice = geminiChoice;
            ViewBag.AccountNumber = accountNumber;
            TempData.Keep();
            return View("Parts_Booking", model);
        }

        [HttpGet]
        public JsonResult FindAccounts(string term) {
            try {
                var accounts = _userProfileDomainService.FindAccountsForPowerUser(term, 10);
                var response = accounts.Items.Select(x => new {
                    label = x.AccountName + "(" + x.AccountNumber + ")",
                    value = x.AccountNumber
                }).ToArray();
                return Json(response, JsonRequestBehavior.AllowGet);
            }
            catch (Exception ex) {
                Logger.Error(ex, ex.Message);
                return null;
            }
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public JsonResult ValidateRTA(int customProductId, int geminiChoice, bool isAsap, string rtaLocal, string tripReference) {
            var rtaItem = new ValidateRtaItem() {
                AccountNumber = null,
                BookingChannel = BookingChannelFlags.Web,
                CustomProductId = customProductId,
                GeminiChoice = (GeminiChoice)geminiChoice,
                IsAsap = isAsap,
                RtaLocal = rtaLocal,
                TripReference = tripReference
            };
            //bool isPowerUserCall = ((UserType == UserIdentityType.OmniBooker || UserType == UserIdentityType.Marshall || UserType == UserIdentityType.SuperBooker) ? true : false));
            var response = _tripDomainService.ValidateRta(rtaItem, false);

            return Json(response, JsonRequestBehavior.DenyGet);
        }
    }
}
