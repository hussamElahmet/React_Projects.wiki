style.css 
`// If you want to override variables do it here
@import "variables";

// Import CoreUI styles
@import "~@coreui/coreui/scss/coreui.scss";

// If you want to add something do it here
@import "custom";

@font-face {
  font-family: avh-font;
  src: url("fonts/Helvetica\ Neue\ Medium\ Extended.otf"),
    url("fonts/Helvetica\ Neue\ Medium\ Extended.ttf");
}

html {
  font-family: avh-font, Fallback, sans-serif;
}

.nav-container .nav-item {
  margin-top: 3%;
  border-radius: 10px;
  background-color: #ebedef !important;
  color: black;
}

.nav-container {
  margin: 3% 0 5% 0;
}

.c-main {
  background: transparent
    linear-gradient(180deg, #dde7ff 0%, #e8efff 60%, #f2f6ff 93%, #f2f6ff 100%)
    0% 0% no-repeat padding-box;
}

.text-theme-blue {
  color: #35488d;
}

.card-3d {
  box-shadow: 0px 3px 6px #adbfe8;
  border-radius: 23px;
  opacity: 0.95;
}

a.active.nav-link {
  background-color: #fefefe !important;
  color: #35488d !important;
  background: transparent linear-gradient(180deg, #ff984326 0%, #ff984300 100%)
    0% 0% no-repeat padding-box;
  opacity: 1;
  border: none;
  border-bottom: 2px solid #fda154 !important;
}

thead {
  background-color: #35488d;
  color: #ffffff;
}

table th:first-child {
  border-radius: 5px 0 0 0;
}

table th:last-child {
  border-radius: 0 5px 0 0;
}

.table th,
.table td {
  border-top-color: transparent;
}

.table-striped tbody tr:nth-of-type(odd) {
  background: #ffffff 0% 0% no-repeat padding-box;
}

.table-striped tbody tr:nth-of-type(even) {
  background: #f2f6ff 0% 0% no-repeat padding-box;
}

.table-min-height {
  padding-bottom: 200px !important;
}

.avh-btn {
  background: #35488d 0% 0% no-repeat padding-box;
  box-shadow: 0px 4px 4px #30c5b629;
  border-radius: 31px;
}

.avh-btn-add {
  position: sticky;
  bottom: 10px;
  padding: 1.5rem;
  font-size: 1.5rem;
  background-color: #fff;
  border-radius: 100%;
  color: #000 !important;
  z-index: 10;
  box-shadow: 1px 1px 20px 0px rgba(0, 0, 0, 0.2);
}

.avh-btn-sticky {
  position: sticky;
  top: 20rem;
  z-index: 1040;
  margin-top: 1.5rem;
  margin-bottom: 1.5rem;
}

.discharge-icon {
  transform: rotate(180deg);
  display: inline-block;
  font-size: small;
  font-weight: bold;
}

.avh-font-bold {
  font-weight: 600 !important;
}

.create-new-btn-absolute {
  position: absolute;
  left: 0;
  right: 0;
  bottom: -35px;
  z-index: 2;
}

.avh-bg-dark {
  background-color: #464646;
}

.avh-new-btn-width {
  width: 415px;
}

/**************/

.create-button {
  background-color: #30c5b6 !important;
  padding: 1.1em !important;
  border-radius: 31px !important;
  box-shadow: 0px 4px 4px #30c5b629;
  border: none !important;
}

.table-title {
  color: #35488d;
  text-transform: uppercase;
  font-size: 25px;
  font-weight: 600;
}
html[dir="rtl"].table-title{
  text-align: right;
}
.action-toggle.dropdown-toggle::after {
  display: none;
}

.action-toggle.dropdown-toggle {
  background-color: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

.advanced-search {
  background-color: #3f5192;
  border-radius: 31px !important;
  border: none !important;
  color: white !important;
  height: 40px !important;
  margin: 0 !important;
}

.advanced-search:hover {
  background-color: #3f5192 !important;
}

.search-input {
  border: 1px solid #707070;
  color: #35488d;
  height: 40px !important;
}

.search-input::placeholder {
  color: #35488d;
}

.search-wrap {
  position: relative;
}

.search-icon {
  position: absolute;
  top: 50%;
  right: 10px;
  left: auto;
  transform: translateY(-50%);
}

html[dir="rtl"] .search-icon {
  position: absolute;
  top: 50%;
  left: 10px;
  right: auto;
  transform: translateY(-50%);
}

.avatar-img {
  border-radius: 100%;
  box-shadow: 0 0 9px 0px #00000036;
}

/**************/

.main-header {
  margin-right: auto;
}

html[dir="rtl"] .main-header {
  margin-right: unset;
  margin-left: auto;
}

.main-header li {
  height: 100%;
  min-width: 130px;
}

.main-header li a {
  height: 100%;
  width: 100%;
  justify-content: center;
  text-transform: uppercase;
}

.main-header-active {
  background: transparent linear-gradient(180deg, #ff984326 0%, #ff984300 100%)
    0% 0% no-repeat padding-box;
  opacity: 1;
  border: none;
  border-bottom: 2px solid #fda154 !important;
}

/*************/
.c-header-nav-items .c-icon {
  color: #3f5192 !important;
}

/*************/

.c-sidebar-nav li {
  background-color: #fff !important;
}

.c-sidebar-nav-dropdown-items .c-sidebar-nav-item {
  background-color: rgb(240, 235, 235) !important;
}

.c-sidebar-nav li a {
  color: #3f5192 !important;
}

.c-sidebar-nav li .c-sidebar-nav-icon {
  color: #3f5192 !important;
}

.c-sidebar-nav-dropdown-toggle::after {
  background-image: url("data:image/svg+xml;charset=utf8,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 11 14'%3E%3Cpath fill='%238a93a2' d='M9.148 2.352l-4.148 4.148 4.148 4.148q0.148 0.148 0.148 0.352t-0.148 0.352l-1.297 1.297q-0.148 0.148-0.352 0.148t-0.352-0.148l-5.797-5.797q-0.148-0.148-0.148-0.352t0.148-0.352l5.797-5.797q0.148-0.148 0.352-0.148t0.352 0.148l1.297 1.297q0.148 0.148 0.148 0.352t-0.148 0.352z'/%3E%3C/svg%3E") !important;
}

.c-sidebar .c-sidebar-nav-link:hover,
.c-sidebar .c-sidebar-nav-dropdown-toggle:hover {
  background-color: #3f5192 !important;
  color: #fff !important;
}

.c-sidebar .c-sidebar-nav-link:hover,
.c-sidebar .c-sidebar-nav-dropdown-toggle:hover .c-sidebar-nav-icon {
  color: #fff !important;
}

.c-sidebar .c-sidebar-minimizer {
  background-color: #3f5192bd !important;
}

.c-sidebar .c-sidebar-nav-link.c-active,
.c-sidebar .c-active.c-sidebar-nav-dropdown-toggle {
  background-color: #3f5192 !important;
  color: #fff !important;
}

/***********/
.w-fcontent {
  width: fit-content !important;
}

.case-tab-wrap {
  overflow-x: scroll;
  overflow-y: hidden;
}

.case-tab-wrap::-webkit-scrollbar {
  height: 0.6rem;
}

.case-tab-wrap::-webkit-scrollbar-track {
  box-shadow: inset 0 0 6px #fda154;
}

.case-tab-wrap::-webkit-scrollbar-thumb {
  background-color: #fda154;
  outline: 1px solid #fda154;
}

.case-tab {
  width: max-content;
  padding-bottom: 1rem;
}

.sidebar-tabs-wrap {
  background-color: #f2f6ff;
}

.sidebar-tabs .nav-link {
  width: 100%;
}

.sidebar-tabs a.active.nav-link {
  font-size: 1.1rem;
  color: #3f5192 !important;
  background: #fff !important;
  border-bottom: none !important;
}

.c-header.c-header-fixed {
  z-index: 1;
}

.logo {
  width: 313px;
  height: 80px;
  object-fit: fill;
  margin-bottom: 20px;
}
.formStyle {
  padding-right: 64px;
  padding-left: 64px;
  padding-bottom: 40px;
}
.loginText {
  top: 250px;
  text-align: center;
  font: normal normal medium 24px/29px Helvetica Neue;
  letter-spacing: 0px;
  color: #35488d;
  opacity: 1;
}
.cardStyle {
  padding-right: 65px;
  padding-left: 65px;
  padding-bottom: 126px;
}
.loginButton {
  top: 684px;
  left: 210px;
  width: inherit;
  height: 50px;
  background: #3f5192 0% 0% no-repeat padding-box;
  border-radius: 31px;
  opacity: 1;
}
.doctor-image {
  height: 100%;
  object-fit: cover;
}
.workingHoures {
  border: 2px solid #35488d;
  border-radius: 10px;
  opacity: 0.95;
  padding: inherit;
  width: fit-content;
  max-width: inherit;
  background-color: white;
}
.occurence-style {
  margin: auto;
  margin-bottom: 13px;
  background-color: white;
}
.occurrences-header {
  margin: 0px;
  margin-bottom: 2px;
  flex: none;
  max-width: none;
  padding-left: 5px;
  background-color: white;
}
.labels {
  text-align: initial;
  float: left;
  display: inline-flex;
  font: normal normal medium 14px/17px Helvetica Neue;
  letter-spacing: 0px;
  color: #35488d;
  text-transform: uppercase;
  opacity: 1;
  display: inline;
  padding-top: 2px;
  margin-bottom: 3px;
}

.labels.clinic-type{
  margin-right: 15px;
}
html[dir="rtl"] .labels {
  text-align: right;
  float: right;
}
.add-new-appontment-titels {
  text-align: left;
  text-shadow: 0 0 #35488d;
}
html[dir="rtl"] .add-new-appontment-titels {
  text-align: right;
}
.header-label {
  letter-spacing: 0px;
  color: #35488d;
  text-transform: uppercase;
  opacity: 1;
  text-align: left;
  font-size: 14px;
  font-weight:400;
  border: none;
  padding: 19px;
  background-color: #cfd3da54;
}
html[dir="rtl"] .header-label{
text-align: right;
}
.save-label {
  width: 350px;
  height: 62px;
  background: #30c5b6 0% 0% no-repeat padding-box;
  border-radius: 31px;
  opacity: 1;
  font-size: medium;
  margin-right: 30px;
  padding: 0%;
  color: white;
}
.save-label:hover {
  background-color: #30c5b6;
  color: white;
}
.cancel-label {
  width: 350px;
  height: 62px;
  border: 1px solid #35488d;
  border-radius: 31px;
  opacity: 1;
  padding: 0%;
}
.cancel-label:hover {
  background-color: red;
}
.add-appoientment-header {
  letter-spacing: 0px;
  color: #35488d;
  text-transform: uppercase;
  opacity: 1;
  text-align: left;
  font-size: x-large;
  font-family: serif;
  font-weight: bolder;
  border: none;
}
.login-form-height {
  height: 598px;
}
.occurrences-header {
  display: contents;
}

a.case-link {
  color: #000;
  text-decoration: none;
}

a.case-link img {
  height: 100px;
  width: auto;
}

.drug-details-table tr th,
.drug-details-table tr td {
  text-align: left;
}

html[dir="rtl"] .drug-details-table tr th,
html[dir="rtl"] .drug-details-table tr td {
  text-align: right;
}

.clinic-card {
  box-shadow: 0px 3px 6px #adbfe8;
  border-radius: 23px;
}

.clinic-card .clinic-icon {
  font-size: 2.5rem !important;
  width: 2.5rem !important;
  height: 2.5rem !important;
}

.clinic-card .clinic-title {
  font-size: 1.1rem;
  text-align: left;
}

html[dir="rtl"] .clinic-card .clinic-title {
  text-align: right;
}

.clinic-card .clinic-subtitle {
  font-size: 1rem;
}

.clinic-card a {
  font-size: 1rem !important;
}

.rounds-show-table td {
  text-align: left;
}

html[dir="rtl"] .rounds-show-table td {
  text-align: right;
}

.form-label {
  text-align: left;
}

html[dir="rtl"] .form-label {
  text-align: right;
}

.clinci-occurrences-header{
  padding: 0;
  margin: 0;
  margin-top: 3px;
  font-size: 13px;
  justify-items: baseline;
  height: 50px;
  align-items: center;
  margin-bottom: 6px;
}
.clinic-occurrence-title{
  padding-left: 4px;
  padding-top: 3%;
  text-align: center;
  width:"max-content";
}

.left-side{
  text-align: left;
}
html[dir="rtl"] .left-side{
  text-align:right;
}


.round-vedio{
width: 1268px;
height: 535px;
background: #aca5a5 0% 0% no-repeat padding-box;
border-radius: 20px;
opacity: 0.65;
}
.round-info{
  background-color: white ;box-shadow: 0px 3px 6px #adbfe8; border-radius: 23px;width: auto;
  margin-left: 20px;
  margin-bottom: 14px;
  padding: 12px;
  padding-bottom: 1px;
  height: auto
}
.participants {
  background-color: white ;box-shadow: 0px 3px 6px #adbfe8; border-radius: 23px;width: auto;
  margin-left: 20px;
  margin-bottom: 14px;
  padding: 12px;
  padding-bottom: 26px;
  height: auto
}
.round-vedio button{
  transform: translateY(269px);
}
.share-section {
  box-shadow: 0px 3px 6px #adbfe8; border-radius: 23px;
}
.round-title-style{
  font-weight: "450";
   text-align:"left";
    color: "#35488D" ;
}
.round-btn-style{
  text-align: "center";
  border-radius: "20px";
  box-shadow: "0px 3px 3px #0000003E";
   background-color: "#35488D";
    width: "40%";
}
`
---------------------------------------------------------------------------------------------------------------------------------------------------------
RoundConferance
`
import React, { useEffect, useState } from "react";
import { useSelector, useDispatch } from "react-redux";
import { useHistory } from "react-router-dom";
import {
  CCol,
  CContainer,
  CRow,
  CFormGroup,
  CLabel,
  CInput,
  CForm,
  CBadge,
  CCard,
  CCardBody,
  CCardHeader,
  CSelect,
  CSwitch,
  CCardFooter,
  CCardTitle, CButton,
  CCardSubtitle,
  CCardImg,
  CCardText, CSpinner
} from "@coreui/react";
import {
  PARTICIPANT_JOINED_ROUND,
  PARTICIPANT_LEAVED_ROUND,
  LIST_JOINED_PARTICIPANTS,
} from "actions/rounds/types";
import {
  getConferenceData,
  publishActiveCase,
  updateAttendance,
  submitRoundRate,
  switchRoundSpeaker,
  endRound,
} from "actions/rounds/rounds";
import ZoomComponent from "views/zoom/ZoomComponent";
import {
  ATTENDANCE_TYPE_LEAVING,
  ATTENDANCE_TYPE_ENTERING,
} from "constants/constants";
import RatingForm from "views/pages/patient/screens/clinic-process/RatingForm";
import { confirmAlert } from "react-confirm-alert";
import OrganizerControls from "./OrganizerControls";
import ActiveCase from "./ActiveCase";

const RoundConference = ({ match }) => {
  const history = useHistory();
  const dispatch = useDispatch();
  const [caseType, setCaseType] = useState("episode");
  const [selectedPatient, setSelectedPatient] = useState(null);
  const [selectedCase, setSelectedCase] = useState(null);
  const [isHost, setIsHost] = useState(false);
  const [endRoundFlag, setEndRoundFlag] = useState(false);
  const loggedInUser = useSelector((state) => state.auth.jwt.user);
  const conferenceRound = useSelector(
    (state) => state.roundsUtilities.conferenceRound
  );
  const roundParticipants = useSelector((state) =>
    state.roundsUtilities.participants
      ? Object.values(state.roundsUtilities.participants)
      : []
  );

  useEffect(() => {
    if (conferenceRound) {
      window.Echo.join(`round.${conferenceRound.id}`)
        .here((users) => {
          dispatch({ type: LIST_JOINED_PARTICIPANTS, payload: users });
        })
        .joining((user) => {
          dispatch({ type: PARTICIPANT_JOINED_ROUND, payload: user });
          dispatch(
            publishActiveCase(conferenceRound.id, {
              activeCase: selectedCase,
              caseType,
              selectedPatient,
            })
          );
          dispatch(
            updateAttendance(conferenceRound.id, {
              type: ATTENDANCE_TYPE_ENTERING,
              user_id: user.id,
            })
          );
        })
        .leaving((user) => {
          dispatch({ type: PARTICIPANT_LEAVED_ROUND, payload: user.id });
          dispatch(
            updateAttendance(conferenceRound.id, {
              type: ATTENDANCE_TYPE_LEAVING,
              user_id: user.id,
            })
          );
        })
        .error((error) => {
          console.error("error>>", error);
        });
    }
  }, [dispatch, conferenceRound, loggedInUser]);

  const receiveChannelActiveCase = (eventCaseData) => {
    if (
      eventCaseData.activeCase &&
      eventCaseData.caseType &&
      eventCaseData.selectedPatient
    ) {
      setSelectedCase(eventCaseData.activeCase);
      setCaseType(eventCaseData.caseType);
      setSelectedPatient(eventCaseData.selectedPatient);
    }
  };

  if (conferenceRound) {
    window.Echo.private(`round.${conferenceRound.id}`).listen(
      "ActiveCase",
      (eventData) => receiveChannelActiveCase(eventData.caseData)
    );
  }

  if (conferenceRound) {
    window.Echo.private(`round.${conferenceRound.id}`).listen(
      "RoundSwitchSpeaker",
      (eventData) => {
        setIsHost(Number(eventData.speaker_id) === Number(loggedInUser.id));
        setSelectedPatient(null);
        setSelectedCase(null);
        setCaseType("episode");
      }
    );
  }

  if (conferenceRound) {
    window.Echo.private(`round.${conferenceRound.id}`).listen("EndRound", () =>
      setEndRoundFlag(true)
    );
  }

  useEffect(() => {
    dispatch(getConferenceData(match.params.sessionToken));
  }, [dispatch, match]);

  useEffect(() => {
    if (conferenceRound) {
      setIsHost(conferenceRound.organizer_id === loggedInUser.id);
    }
  }, [conferenceRound, loggedInUser]);

  const onSelectCase = (caseValue) => {
    setSelectedCase(caseValue);
    dispatch(
      publishActiveCase(conferenceRound.id, {
        activeCase: caseValue,
        caseType,
        selectedPatient,
      })
    );
  };
  const onSelectPatient = (patientValue) => {
    setSelectedPatient(patientValue);
  };

  const onSelectCaseType = (event) => {
    setCaseType(event.target.value);
  };

  const submitRate = (formData) => {
    dispatch(submitRoundRate(formData));
  };

  if (endRoundFlag) {
    confirmAlert({
      title: "Round is Finished",
      customUI: ({ onClose }) => (
        <RatingForm
          onClose={onClose}
          model_id={conferenceRound.id}
          submitRate={submitRate}
          message="The round is finished, thanks for using our system."
        />
      ),
      afterClose: () => history.push("/rounds/my-rounds"),
    });
  }
  const [selectedSpeaker, setSelectedSpeaker] = useState(null);

  const availableConsultants = roundParticipants
    ? roundParticipants.filter((item) =>
      conferenceRound.consultantsIds.includes(item.id)
    )
    : [];

  const renderSpeakerOption = () =>
    availableConsultants.map((item) => (
      <option value={item.id}>{item.first_name}</option>
    ));

  const onSwitchSpeaker = () => {
    if (selectedSpeaker) {
      confirmAlert({
        title: "Are you sure?",
        message: "You want to switch controls to another speaker.",
        buttons: [
          {
            label: "Yes",
            onClick: () => {
              dispatch(
                switchRoundSpeaker(conferenceRound.id, {
                  speaker_id: selectedSpeaker,
                })
              );
            },
          },
          {
            label: "No",
          },
        ],
      });
    }
  };

  const onEndRound = () => {
    confirmAlert({
      title: "Are you sure you want to end the round?",
      buttons: [
        {
          label: "Yes",
          onClick: () => {
            dispatch(endRound(conferenceRound.id));
          },
        },
        {
          label: "No",
        },
      ],
    });
  };

  const renderSwitchSpeakerOptions = () => {
    if (availableConsultants.length > 1) {
      return (
        <>
          <CRow style={{ marginTop: "30px" }}>
            <CCol md="8">
              <CLabel>Available Speakers:</CLabel>
              <CSelect
                value={selectedSpeaker}
                onChange={(event) => setSelectedSpeaker(event.target.value)}
              >
                <optionConsultants value={0}>Select Speaker</optionConsultants>
                {renderSpeakerOption()}
              </CSelect>
            </CCol>
            <CCol md="2" className="mt-2">
              <CButton className="btn-danger" onClick={onSwitchSpeaker}>
                Switch
              </CButton>
            </CCol>
          </CRow>
          <br />
          <CRow>
            <CCol md="3">
              <CButton className="btn btn-danger mb-5 text-center item-align-center" style={{ boxShadow: "0px 2px 6px red", borderRadius: "20px", width: "142px" }} onClick={onEndRound}>
                End Round
              </CButton>
            </CCol>
          </CRow>
        </>
      );
    }
    return <span>Your the only online Organizer of this Round.</span>;
  };

  return conferenceRound ? (

    <CContainer>
      <CRow className="justify-content-between align-items-center my-1">
        <CCol>
          <div className="float-left table-title pb-3">Round Info
          </div>
        </CCol>
      </CRow>
      <CCol xs="12">
        <CRow>

          {/*  vedio section */}
          <CCol xs="8" className="round-vedio m-0 p-0">
            {/* <CButton className="btn btn-primary btn-lg " style={{ textAlign: "center", borderRadius: "20px", boxShadow: "2px 16px 6px #35488d;", backgroundColor: "#35488D", width: "20%", boxShadow: "0px 2px 3px blue" }}>JOIN MEETING</CButton> */}

            {conferenceRound && conferenceRound.zoom_meeting_id && (
              <ZoomComponent
                meetingNumber={conferenceRound.zoom_meeting_id}
                passWord={conferenceRound.zoom_meeting_password}
                userName={`${loggedInUser.first_name} ${loggedInUser.last_name}`}
                role={isHost ? 1 : 0}
              />
            )}

          </CCol>
          {/* slidebar section -1  */}
          <CCol xs="4" style={{ height: "auto", width: "auto" }} className="m-0 p-0">
            <CCol xs="12" className="round-info" >
              <CCard className="border-0 mb-0">
                <CCardTitle> <h3 className="text-left font-bold m-0 mt-2 " style={{ fontSize: "x-large", opacity: "1", color: "#35488D", fontWeight: "700" }}>  {conferenceRound.title}</h3></CCardTitle>
                {/* <CCardSubtitle className="text-left" style={{ fontSize: "medium", opacity: "1", color: "#35488D", letterSpacing: "0px", marginTop: "14px" }}>The impact of phisic round on the attiude of medical students towwards phyisic as and career</CCardSubtitle> */}
                <CRow className="mt-3">
                  <CCol xs="2" >
                    <CCardImg src="https://cdn.pixabay.com/photo/2018/08/28/12/41/avatar-3637425_960_720.png" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "7px", objectFit: "cover" }} />
                  </CCol>
                  <CCol>


                    <div style={{ paddingLeft: "14px", paddingBottom: "10px", fontSize: "15px", textAlign: "left" }}> {conferenceRound.organizer_id === loggedInUser.id &&
                      renderSwitchSpeakerOptions()}</div>

                    {/* 
                    <h3 className="font-weight-bold" style={{ paddingLeft: "14px", fontSize: "15px", textAlign: "left" }}>Ahmed shaban</h3>
                    <p style={{ paddingLeft: "14px", fontSize: "15px", textAlign: "left" }}>Oginizer</p> */}
                    <h3 className="font-weight-bold" style={{ paddingLeft: "14px", fontSize: "15px", textAlign: "left" }}>Time</h3>
                    <p style={{ paddingLeft: "14px", fontSize: "15px", textAlign: "left" }}> {`from  ${conferenceRound.from} to ${conferenceRound.to}`}</p>
                  </CCol>

                </CRow>
                {/* <CRow> */}
                {/* <CCol> */}

                {/* <CButton className="btn btn-danger mb-5 text-center item-align-center" style={{ boxShadow: "0px 2px 6px red", borderRadius: "20px", width: "142px" }} >END ROUND</CButton> */}
                {/* </CCol> */}
                {/* </CRow> */}
              </CCard>
            </CCol>

            {/* slidebar section -2  */}
            <CCol xs="12" className="participants">
              <CCardTitle ><h3 style={{ fontWeight: "650", textAlign: "left", color: "#35488D" }}>Participants</h3></CCardTitle>
              <CRow>
                <CCol xs="2">
                  <CCardImg src="https://cdn.pixabay.com/photo/2018/08/28/12/41/avatar-3637425_960_720.png" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "7px", objectFit: "cover" }} />
                </CCol>
                <CCol xs="8">
                  <CCardTitle ><h3 style={{ fontWeight: "600", textAlign: "left", color: "#35488D", marginTop: "7%" }}>
                    <span>{`Participants: ${roundParticipants ? roundParticipants.length : 0}`}</span>
                  </h3></CCardTitle>
                </CCol>
                {/* <CCol >
                  <CButton class="btn btn-secondary dropdown-toggle" type="button" id="dropdownMenuButton" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false" />
                </CCol> */}
              </CRow>
              <CRow>
                <CCol>
                  {/* <CButton className="btn btn-primary btn-lg" style={{ textAlign: "center", borderRadius: "20px", boxShadow: "0px 3px 3px #0000003E;", backgroundColor: "#35488D", width: "40%" }}>SWITCH</CButton> */}
                </CCol>
              </CRow>
            </CCol>
          </CCol>
          {isHost && (
            <OrganizerControls
              onSelectCaseType={onSelectCaseType}
              caseType={caseType}
              onSelectPatient={onSelectPatient}
              selectedPatient={selectedPatient}
              onSelectCase={onSelectCase}
              selectedCase={selectedCase}
            />
          )}

              {selectedCase && (
                <ActiveCase
                  activeCase={selectedCase}
                  caseType={caseType}
                  patient={selectedPatient}
                />
              )}
            
        </CRow>
      </CCol>

    </CContainer>

  ) : (
    <CSpinner
      style={{ width: "4rem", height: "4rem" }}
      color="info"
      variant="grow"
    />
  );
};

export default RoundConference;
`
---------------------------------------------------------------------------------------------------------------------------------------------------------
Oganizer : 
`
import React from "react";
import { useSelector, useDispatch } from "react-redux";
import { CCol, CRow, CLabel, CSelect, CButton, CCard, CCardImg, CCardTitle } from "@coreui/react";
import { Api, getTokenHeader } from "services/Api";
import AsyncSelect from "react-select/async";
import { filterCases, endRound } from "actions/rounds/rounds";
import { TYPE_APPOINTMENT, TYPE_EPISODE } from "constants/constants";
import ConsultationNote from "./ConsultationsNote";

const CaseList = ({ cases, onSelectCase, selectedCase, selectedPatient }) =>
  cases.map((item) => {
    if (
      selectedCase &&
      selectedCase.id === item.id &&
      selectedCase.round_consultation_text !== item.round_consultation_text
    ) {
      onSelectCase(item);
    }
    if (selectedPatient) {
      const nameIntials = `${selectedPatient.first_name[0].toUpperCase()}. ${selectedPatient.last_name[0].toUpperCase()}.`;
      return (
        <option key={item.id} value={item.id}>
          {`${nameIntials}_${selectedPatient.gender}_${item.case_location}`}
        </option>
      );
    }
    return "";
  });

const OrganizerControls = ({
  onSelectCaseType,
  caseType,
  onSelectPatient,
  selectedPatient,
  onSelectCase,
  selectedCase,
}) => {
  const dispatch = useDispatch();
  const cases = useSelector((state) => state.roundsUtilities.cases);
  const conferenceRound = useSelector(
    (state) => state.roundsUtilities.conferenceRound
  );

  const getPatientOptions = async (inputValue) => {
    const url = `/api/admin/rounds/accessible-patients?q=${inputValue}`;
    const options = await Api.get(url, {
      ...getTokenHeader(),
    }).then((response) => response.data.data);
    return options || [];
  };

  const onFilterCases = () => {
    if (selectedPatient) {
      dispatch(filterCases(caseType, selectedPatient.id, conferenceRound.id));
    }
  };
return (
    <>
      <CCol xs="12" style={{paddingLeft:"0px",paddingRight:"0px"}}>
        <CCard className="mt-3 p-5 share-section text-theme-blue"  >
          <CCardTitle className="text-left mt-2" style={{ marginBottom: "30px" }}><h3 className="round-title-style">CASE OF PATIENT</h3></CCardTitle>
          <CRow>
            <CCol className="justify-content-center">
              <CRow>
                <CCol className="justify-content-center">
                  <CLabel>Type:</CLabel>
                  <CSelect value={caseType} onChange={onSelectCaseType}>
                    <option value={TYPE_EPISODE}>Episode</option>
                    <option value={TYPE_APPOINTMENT}>Appointment</option>
                  </CSelect>
                </CCol>
                <CCol className="justify-content-center">
                  <CLabel>Available Cases:</CLabel>
                  <AsyncSelect
                    cacheOptions
                    loadOptions={(inputValue) => getPatientOptions(inputValue)}
                    getOptionLabel={(option) =>
                      `${option.first_name} ${option.last_name}`
                    }
                    getOptionValue={(option) => option.id}
                    value={selectedPatient}
                    onChange={onSelectPatient}
                  />
                </CCol>
                <CCol className="justify-content-center">
                  <CButton color="info" className="btn btn-primary btn-lg" style={{ textAlign: "center", borderRadius: "20px", boxShadow: "0px 3px 3px #0000003E;", backgroundColor: "#35488D", width: "56%" }} onClick={onFilterCases}>
                    filter
                  </CButton>
                </CCol>
              </CRow>
            </CCol>
          </CRow>
        </CCard>
      </CCol>

      {/* result case list  */}

      <CCol xs="12"  style={{paddingLeft:"0px",paddingRight:"0px"}}>
        <CCard className="mt-3 p-5 share-section text-theme-blue"  >
          <CCardTitle className="text-left mt-2" style={{ marginBottom: "30px" }}><h3 className="round-title-style">RESULT CASE LIST</h3></CCardTitle>
          <CRow>
            <CCol xs="1">
              <CCardImg src="https://cdn.pixabay.com/photo/2018/08/28/12/41/avatar-3637425_960_720.png" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "7px", objectFit: "cover" }} />
            </CCol>
            <CCol className="d-flex flex-column justify-content-center">

              {(cases && (
                <>
                  <CLabel>Result Cases List:</CLabel>
                  <CSelect
                    onChange={(event) => {
                      const valCase = cases.find(
                        (item) => Number(item.id) === Number(event.target.value)
                      );
                      if (valCase) {
                        onSelectCase(valCase);
                      }
                    }}
                  >
                    <option value={0}>Select Case</option>
                    <CaseList
                      cases={cases}
                      selectedPatient={selectedPatient}
                      onSelectCase={onSelectCase}
                      selectedCase={selectedCase}
                    />
                  </CSelect>
                </>
              )) || <p>No available Cases.</p>}
            </CCol>

          </CRow>
        </CCard>
      </CCol>

      {/* Consultation Note */}

              {selectedCase && (
                <ConsultationNote
                  selectedCase={selectedCase}
                  caseType={caseType}
                  selectedPatient={selectedPatient}
                />
              )}
      




    </>
  );
};

export default OrganizerControls;
`
---------------------------------------------------------------------------------------------------------------------------------------------------------
ActiveCase.js 
`
import React from "react";
import { useDispatch, useSelector } from "react-redux";
import {
  CCol,
  CRow,
  CCard,
  CCardBody,
  CTabs,
  CNav,
  CNavItem,
  CNavLink,
  CTabPane,
  CFormGroup, CDataTable, CTabContent, CCardTitle
} from "@coreui/react";
import i18next from "i18next";
import Investigation from "views/episode-management/screens/spoke/cases/tabs/investigation/Investigation";
import find from "lodash/find";
import {
  fetchPrescriptionUtilities,
  fetchPrescriptions,
} from "actions/prescriptions/prescriptions";
import { getEpisodeChronicDiseases } from "actions/episodes/episodes";
import { fetchInvestigations } from "actions/episodes/investigations";
import { TYPE_EPISODE } from "constants/constants";
import Charts from "views/charts/Charts";
import ObjectDetails from "views/partials/ObjectDetails";
import CaseCard from "./CaseCard";

const ActiveCase = ({ activeCase, caseType, patient }) => {
  // const { episodeId } = useParams();
  const dispatch = useDispatch();
  const prescriptions = useSelector((state) => state.prescriptions.data);
  const utilities = useSelector((state) => state.prescriptionUtilities);
  const chronicDiseases = useSelector(
    (state) => state.episodeUtilities.chronicDiseases
  );

  const removeHtmlTags = (text) => text.replace(/<\/?[^>]+(>|$)/g, "");

  const getPrescriptionsList = () => {
    if (prescriptions) {
      return prescriptions.map((item) => {
        const timeUnit = find(utilities.time_units, {
          id: parseInt(item.frequency_time_unit, 10),
        });
        const Ifrequency = `Once every ${item.frequency} ${timeUnit.title ? timeUnit.title : "NA"
          }`;
        const route = find(utilities.routes, {
          id: parseInt(item.route, 10),
        });
        const Iroute = route ? route.title : item.route;
        return { ...item, frequency: Ifrequency, route: Iroute };
      });
    }
    return [];
  };
  const fields = [
    "drug",
    { key: "statusText", label: "status" },
    "dosage",
    "frequency",
  ];

  const onActiveTabChange = (activeTab) => {
    switch (activeTab) {
      case "Prescription":
        dispatch(fetchPrescriptionUtilities());
        dispatch(fetchPrescriptions(activeCase.id, caseType));
        break;
      case "Investigation":
        dispatch(fetchInvestigations(activeCase.id, caseType));
        break;
      default:
        // TBD - Add the default active tab here!
        break;
    }
  };

  const SideBar = () => (
    <CNav variant="tabs">
    {caseType === TYPE_EPISODE && (
        <>
          <CNavItem>
            <CNavLink data-tab="MedicalHistory">
              {i18next.t("Medical History")}
            </CNavLink>
          </CNavItem>
          <CNavItem >
            <CNavLink data-tab="VitalSigns" >
              {i18next.t("Vital Signs")}
            </CNavLink>
          </CNavItem>
        </>
      )}
      <CNavItem >
        <CNavLink data-tab="Diagnosis">{i18next.t("Diagnosis")}</CNavLink>
      </CNavItem>
      <CNavItem >
        <CNavLink data-tab="Investigation">
          {i18next.t("investigation")}
        </CNavLink>
      </CNavItem>
      <CNavItem >
        <CNavLink data-tab="Prescription">{i18next.t("prescription")}</CNavLink>
      </CNavItem>
    </CNav>
  );

  const TabsContent = () => (
    <CTabContent>
      <CTabPane data-tab="MedicalHistory" >
        <ObjectDetails
          object={activeCase}
          listItems={[
            "chief_complaint",
            "examination",
            "present_illness_history",
          ]}
        />
      </CTabPane>
      <CTabPane data-tab="VitalSigns" >
        <Charts />
      </CTabPane>
      <CTabPane data-tab="Diagnosis" > 
        <CDataTable
          items={activeCase.icds ? activeCase.icds : []}
          fields={["code", "title"]}
          striped
          scopedSlots={{
            title: (item) => <td>{removeHtmlTags(item.title)}</td>,
          }}
        />
      </CTabPane>
      <CTabPane data-tab="Investigation">
        <Investigation
          modelId={activeCase.id}
          patientId={activeCase.patient_id}
          isPatientView
        />
      </CTabPane>
      <CTabPane data-tab="Prescription">
        <CDataTable
          items={getPrescriptionsList()}
          fields={fields}
          striped
          scopedSlots={{
            drug: (item) => <td>{item.drug.drug_name}</td>,
          }}
        />
      </CTabPane>
    </CTabContent>
  );

  return (

    <CCol xs="12" style={{paddingLeft:"0px",paddingRight:"0px"}}>
    <CCard className="mt-3 p-5 share-section text-theme-blue"  >
    <CCardTitle className="text-left mt-2" style={{ marginBottom: "30px" }}><h3 className="round-title-style">SHARED DATA </h3></CCardTitle>
    <CRow>
      <CCol lg={12}>
        <CCard>
          <CCardBody>
            <CTabs
              activeTab="details"
              onActiveTabChange={(activeTab) => onActiveTabChange(activeTab)}
            >
           {SideBar()}
           {TabsContent()}
            </CTabs>
          </CCardBody>
        </CCard>
      </CCol>
    </CRow>
      
 
    </CCard>
    </CCol>
  );
};

export default ActiveCase;
`
---------------------------------------------------------------------------------------------------------------------------------------------------------
CaseCard.js 
`import React from "react";
import { CCol, CRow, CCallout } from "@coreui/react";
import { getAge } from "helpers/helpers";

const CaseCard = ({ roundCase, patient, cardColor }) => (
  <CCallout
    color={cardColor || "sucess"}
    className="bg-secondary"
    style={{ borderLeftWidth: "20px", borderRadius: "5px", padding: "2%" }}
  >
    <CRow>
      <CCol xs="12">
        <CRow>
          <CCol className="d-flex flex-column justify-content-center  text-left">
            <strong>
              {`${patient.first_name[0].toUpperCase()}. ${patient.last_name[0].toUpperCase()}.`}
            </strong>
          </CCol>
          <CCol className="d-flex flex-column justify-content-center text-left">
            <strong>Age </strong> {getAge(patient.birth_date)}
          </CCol>
          <CCol className="d-flex flex-column justify-content-center  text-left">
            <strong>Gender </strong> {patient.gender}
          </CCol>
          <CCol className="d-flex flex-column justify-content-center  text-left">
            <strong>Location </strong> {roundCase.case_location}
          </CCol>
          <CCol className="d-flex flex-column justify-content-center  text-left">
            <strong>Date</strong>
            {roundCase.case_date}
          </CCol>
          <CCol className="d-flex flex-column justify-content-center  text-left">
            <strong>Round Consultation </strong>
            {roundCase.round_consultation_text}
          </CCol>
          <br />
        </CRow>
      </CCol>
    </CRow>
  </CCallout>
);
export default CaseCard;
`
---------------------------------------------------------------------------------------------------------------------------------------------------------
Consulation Note
`
import React, { useEffect } from "react";
import { useForm } from "react-hook-form";
import { useSelector, useDispatch } from "react-redux";
import {
  CCol,
  CLabel,
  CButton,
  CTextarea,
  CForm, CCard, CRow, CCardTitle, CCardImg
} from "@coreui/react";
import { addConsultationNote, filterCases } from "actions/rounds/rounds";

const ConsultationNote = ({ caseType, selectedCase, selectedPatient }) => {
  const dispatch = useDispatch();
  const conferenceRound = useSelector(
    (state) => state.roundsUtilities.conferenceRound
  );

  const { register, handleSubmit, setValue } = useForm({
    mode: "onBlur",
    defultValues: { note: selectedCase.round_consultation_text },
  });

  useEffect(() => {
    setValue("note", selectedCase.round_consultation_text);
  }, [setValue, selectedCase]);

  const onConsultationSubmit = (data) => {
    if (selectedCase && conferenceRound) {
      const preparedData = {
        ...data,
        round_id: conferenceRound.id,
        case_type: caseType,
        case_id: selectedCase.id,
      };
      console.log("submit note", preparedData);
      console.log("onConsultationSubmit" + onConsultationSubmit);
      dispatch(addConsultationNote(conferenceRound.id, preparedData)).then(
        () => {
          dispatch(
            filterCases(caseType, selectedPatient.id, conferenceRound.id)
          );
        }

      );
    }
  };

  return (

    <CCol xs="12"  style={{paddingLeft:"0px",paddingRight:"0px"}}>
      <CCard className="mt-3 p-5 share-section text-theme-blue"  >
        <CRow>
          <CCol xs="1">
            <CCardImg src="https://cdn.pixabay.com/photo/2018/08/28/12/41/avatar-3637425_960_720.png" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "7px", objectFit: "cover" }} />
          </CCol>
          <CCol className="d-flex flex-column justify-content-center">

            <CForm
              onSubmit={handleSubmit(onConsultationSubmit)}
              className="form-inline"
              style={{ width: "100%" }}
            >

              <CCol md="12">
                <CLabel>Consultation Note</CLabel>
                <CTextarea
                  style={{ width: "100%" }}
                  class="form-control"
                  name="note"
                  id="note"
                  rows="5"
                  placeholder="Notes..."
                  innerRef={register}
                />
              </CCol>
              <CCol md="12">
                <CButton className="btn btn-primary btn-lg" style={{ textAlign: "center", borderRadius: "20px", boxShadow: "0px 3px 3px #0000003E;", backgroundColor: "#35488D", width: "26%" }} type="submit" >
                  Save
                </CButton>
              </CCol>
            </CForm>
          </CCol>
        </CRow>
      </CCard>
    </CCol>

  );
};

export default ConsultationNote;
`
---------------------------------------------------------------------------------------------------------------------------------------------------------
zoom component 
`
import React, { useEffect } from "react";
import { ZoomMtg } from "@zoomus/websdk";
import "./ZoomComponent.css";

const crypto = require("crypto"); // crypto comes with Node.js
// document.getElementById("zmmtg-root").style.display = "block";
ZoomMtg.setZoomJSLib("https://source.zoom.us/1.9.7/lib", "/av");
ZoomMtg.preLoadWasm();
ZoomMtg.prepareWebSDK();
ZoomMtg.i18n.load("en-US");
// ZoomMtg.i18n.reload("en-US");
class ZoomComponent extends React.Component {
  constructor(props) {
    super(props);
    this.meetingNumber = props.meetingNumber;
    this.passWord = props.passWord;
    this.userName = props.userName;
    this.role = 1; // props.role;
    this.apiKey = "W-O__TBxSvaAHlM9Us5NnQ";
    this.apiSecret = "JZK1SEqgXkTCE6qKlgcWFuF29qAgAHcjAcHq";
    this.leaveUrl = "http://localhost:3000/#/rounds/my-rounds";
    this.userEmail = "";
    this.registrantToken = "";
  }

  componentDidMount() {
    if (document.getElementById("zmmtg-root")) {
      document.getElementById("zmmtg-root-destination").appendChild(document.getElementById("zmmtg-root"));
      document.getElementById("zmmtg-root").style.display = "block";
    }
    console.log("componenet did mount function", this.role);
  }

  getSignature(e) {
    e.preventDefault();
    document.getElementById("zmmtg-root").style.display = "block";
    document.getElementById("zoom-join-controls").style.display = "none";
    const resSignature = this.generateSignature();
    if (resSignature) {
      this.startMeeting(resSignature);
    } else {
      console.error("error empty signature", resSignature);
    }
  }

  generateSignature() {
    // Prevent time sync issue between client signature generation and zoom
    const timestamp = new Date().getTime() - 30000;
    const msg = Buffer.from(
      this.apiKey + this.meetingNumber + timestamp + this.role
    ).toString("base64");
    const hash = crypto
      .createHmac("sha256", this.apiSecret)
      .update(msg)
      .digest("base64");
    const signature = Buffer.from(
      `${this.apiKey}.${this.meetingNumber}.${timestamp}.${this.role}.${hash}`
    ).toString("base64");
    return signature;
  }

  startMeeting(signature) {
    console.log("signature >>>", signature);
    ZoomMtg.init({
      leaveUrl: this.leaveUrl,
      isSupportAV: true,
      debug: true,
      success: (success) => {
        console.log("Success init", success);
        ZoomMtg.join({
          signature,
          meetingNumber: this.meetingNumber,
          userName: this.userName,
          apiKey: this.apiKey,
          userEmail: this.userEmail,
          passWord: this.passWord,
          tk: this.registrantToken,
          success: (successRes) => {
            console.log("success join:", successRes);
          },
          error: (error) => {
            console.error("error join:", error);
          },
        });
      },
      error: (error) => {
        console.log("init error", error);
      },
    });
  }

  render() {
    return (
      <div>
        <main id="zoom-join-controls round-vedio m-0 p-0">
              
          <button   className="btn btn-primary btn-lg " style={{ textAlign: "center", borderRadius: "20px", boxShadow: "2px 16px 6px #35488d;", backgroundColor: "#35488D", width: "30%", boxShadow: "0px 2px 3px blue" }} type="button" onClick={(event) => this.getSignature(event)}>
            Join Meeting
          </button>
        </main>
        <div id="zmmtg-root-destination" />
      </div>
    );
  }
};

export default ZoomComponent;

`
---------------------------------------------------------------------------------------------------------------------------------------------------------