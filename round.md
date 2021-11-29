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
  CCardText,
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
import "../../../scss/style.scss";
import RatingForm from "views/pages/patient/screens/clinic-process/RatingForm";
import { confirmAlert } from "react-confirm-alert";
import OrganizerControls from "./OrganizerControls";
import ActiveCase from "./ActiveCase";

// delete after edit 
import { fetchRound, startRound } from "actions/rounds/rounds";
import { FETCH_ROUND } from "actions/rounds/types";
import { ROUND_STATUS_SCHEDULED, ROUND_STATUS_STARTED } from "constants/constants";
import CIcon from "@coreui/icons-react";
import { cilLocationPin, cilScreenDesktop } from "@coreui/icons";
import Card from "views/pages/payment/screens/Card";
// 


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
          <CRow>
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
            <CCol md="2">
              <CButton className="btn-danger" onClick={onSwitchSpeaker}>
                Switch
              </CButton>
            </CCol>
          </CRow>
          <br />
          <CRow>
            <CCol md="3">
              <CButton className="btn-danger" onClick={onEndRound}>
                End Round
              </CButton>
            </CCol>
          </CRow>
        </>
      );
    }
    return <span>Your the only online Organizer of this Round.</span>;
  };

  return (
    // conferenceRound ? (
    //   <CCard>
    //     <CCardBody>
    //       <CCardBody>
    //         <CRow style={{ textAlign: "center" }}>
    //           <CCol xs="12">
    //             <CCardTitle
    //               className="bg-dark"
    //               style={{
    //                 borderRadius: "10px",
    //                 width: "50%",
    //                 marginLeft: "25%",
    //               }}
    //             >
    //               {conferenceRound.title}
    //             </CCardTitle>
    //           </CCol>
    //         </CRow>
    //         <CRow>
    //           <CCol xs="12">
    //             <CCardTitle>
    //               {`from  ${conferenceRound.from} to ${conferenceRound.to}`}
    //             </CCardTitle>
    //             <span>{`Participants: ${
    //               roundParticipants ? roundParticipants.length : 0
    //             }`}</span>
    //           </CCol>
    //         </CRow>
    //       </CCardBody>
    //       <CRow>
    //         <CCol xs="12">
    //           {conferenceRound && conferenceRound.zoom_meeting_id && (
    //             <ZoomComponent
    //               meetingNumber={conferenceRound.zoom_meeting_id}
    //               passWord={conferenceRound.zoom_meeting_password}
    //               userName={`${loggedInUser.first_name} ${loggedInUser.last_name}`}
    //               role={isHost ? 1 : 0}
    //             />
    //           )}
    //         </CCol>
    //       </CRow>
    //       <hr />
    //       {conferenceRound.organizer_id === loggedInUser.id &&
    //         renderSwitchSpeakerOptions()}
    //       <br />
    //       <hr />
    //       <br />
    //       {isHost && (
    //         <OrganizerControls
    //           onSelectCaseType={onSelectCaseType}
    //           caseType={caseType}
    //           onSelectPatient={onSelectPatient}
    //           selectedPatient={selectedPatient}
    //           onSelectCase={onSelectCase}
    //           selectedCase={selectedCase}
    //         />
    //       )}
    //       <hr />
    //       <CRow>
    //         <CCol>
    //           <CCardTitle className="text-center">Shared Data</CCardTitle>
    //           <CCardBody>
    //             {selectedCase && (
    //               <ActiveCase
    //                 activeCase={selectedCase}
    //                 caseType={caseType}
    //                 patient={selectedPatient}
    //               />
    //             )}
    //           </CCardBody>
    //         </CCol>
    //       </CRow>
    //     </CCardBody>
    //   </CCard>
    // ) : (
    //   <CSpinner
    //     style={{ width: "4rem", height: "4rem" }}
    //     color="info"
    //     variant="grow"
    //   />
    <CContainer>
      <CRow className="justify-content-between align-items-center my-1">
        <CCol>
          <div className="float-left table-title pb-3">Round Info
          </div>
        </CCol>
      </CRow>
      <CCol xs="12">
        <CRow>
          <CCol xs="8" className="round-vedio m-0 p-0">
            <CButton className="btn btn-primary btn-lg " style={{ textAlign: "center", borderRadius: "20px", boxShadow: "2px 16px 6px #35488d;", backgroundColor: "#35488D", width: "20%", boxShadow: "0px 2px 3px blue" }}>JOIN MEETING</CButton>

          </CCol>
          <CCol xs="4" style={{ height: "auto", width: "auto" }} className="m-0 p-0">
            <CCol xs="12" className="round-info" >
              <CCard className="border-0 mb-0">
                <CCardTitle> <h3 className="text-left font-bold m-0 mt-2 " style={{ fontSize: "x-large", opacity: "1", color: "#35488D", fontWeight: "700" }}>Round Info</h3></CCardTitle>
                <CCardSubtitle className="text-left" style={{ fontSize: "medium", opacity: "1", color: "#35488D", letterSpacing: "0px", marginTop: "14px" }}>The impact of phisic round on the attiude of medical students towwards phyisic as and career</CCardSubtitle>
                <CRow className="mt-5">
                  <CCol xs="2" >
                    <CCardImg src="https://cdn.pixabay.com/photo/2018/08/28/12/41/avatar-3637425_960_720.png" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "7px", objectFit: "cover" }} />
                  </CCol>
                  <CCol>
                    <h3 className="font-weight-bold" style={{ paddingLeft: "14px", fontSize: "15px", textAlign: "left" }}>Ahmed shaban</h3>
                    <p style={{ paddingLeft: "14px", fontSize: "15px", textAlign: "left" }}>Oginizer</p>
                    <h3 className="font-weight-bold" style={{ paddingLeft: "14px", fontSize: "15px", textAlign: "left" }}>Time</h3>
                    <p style={{ paddingLeft: "14px", fontSize: "15px", textAlign: "left" }}>09:00 AM - 08:30 PM</p>
                  </CCol>

                </CRow>
                <CRow>
                  <CCol>
                    <CButton className="btn btn-danger mb-5 text-center item-align-center" style={{ boxShadow: "0px 2px 6px red", borderRadius: "20px", width: "142px" }} >END ROUND</CButton>
                  </CCol>
                </CRow>
              </CCard>
            </CCol>
            <CCol xs="12" className="participants">
              <CCardTitle ><h3 style={{ fontWeight: "650", textAlign: "left", color: "#35488D" }}>Participants</h3></CCardTitle>
              <CRow>
                <CCol xs="2">
                  <CCardImg src="https://cdn.pixabay.com/photo/2018/08/28/12/41/avatar-3637425_960_720.png" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "7px", objectFit: "cover" }} />
                </CCol>
                <CCol xs="8">
                  <CCardTitle ><h3 style={{ fontWeight: "600", textAlign: "left", color: "#35488D", marginTop: "7%" }}>Hussam Elahmet</h3></CCardTitle>
                </CCol>
                <CCol >
                  <CButton class="btn btn-secondary dropdown-toggle" type="button" id="dropdownMenuButton" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false" />
                </CCol>
              </CRow>
              <CRow>
                <CCol>
                  <CButton className="btn btn-primary btn-lg" style={{ textAlign: "center", borderRadius: "20px", boxShadow: "0px 3px 3px #0000003E;", backgroundColor: "#35488D", width: "40%" }}>SWITCH</CButton>
                </CCol>
              </CRow>
            </CCol>
          </CCol>




          {/* <div className="d-flex" style={{marginTop:"20px"}}>
                  <CCardImg src="https://picsum.photos/200/300?random=1" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "3px" }} />
                      <div className="mt-3 text-align-center justify-content-center" >
                      <h3 className="font-weight-bold" style={{paddingLeft:"14px",fontSize:"15px",textAlign:"left"}}>Ahmed shaban</h3>
                      <p style={{paddingLeft:"14px",fontSize:"15px",textAlign:"left"}}>Oginizer</p>
                      <h3 className="font-weight-bold" style={{paddingLeft:"14px",fontSize:"15px",textAlign:"left"}}>Time</h3>
                      <p style={{paddingLeft:"14px",fontSize:"15px",textAlign:"left"}}>09:00 AM - 08:30 PM</p>
                      <CButton className="btn btn-danger mb-5 text-center item-align-center" style={{boxShadow:"0px 2px 6px red",borderRadius:"20px"}} >END ROUND</CButton>
                      </div>

                </div> */}
          {/* share a case */}
          <CCol xs="12">
            <CCard className="mt-5 p-5 share-section text-theme-blue"  >
              <CCardTitle className="text-left mt-2" style={{ marginBottom: "30px" }}><h3 className="round-title-style">Participants</h3></CCardTitle>
              <CRow>
                <CCol className="justify-content-center">
                  <CLabel>Available Speakers:</CLabel>
                  <CSelect
                    value={selectedSpeaker}
                    onChange={(event) => setSelectedSpeaker(event.target.value)}
                  >
                    <optionConsultants value={0}>Select Speaker</optionConsultants>
                    {renderSpeakerOption()}
                  </CSelect>
                </CCol>

                <CCol className="justify-content-center">
                  <CLabel>Available Speakers:</CLabel>
                  <CSelect
                    value={selectedSpeaker}
                    onChange={(event) => setSelectedSpeaker(event.target.value)}
                  >
                    <optionConsultants value={0}>Select Speaker</optionConsultants>
                    {renderSpeakerOption()}
                  </CSelect>
                </CCol>


                <CCol className="justify-content-center">
                  <CLabel>Available Speakers:</CLabel>
                  <CSelect
                    value={selectedSpeaker}
                    onChange={(event) => setSelectedSpeaker(event.target.value)}
                  >
                    <optionConsultants value={0}>Select Speaker</optionConsultants>
                    {renderSpeakerOption()}
                  </CSelect>
                </CCol>


                <CCol className="justify-content-center">
                  <CButton className="btn btn-primary btn-lg" style={{ textAlign: "center", borderRadius: "20px", boxShadow: "0px 3px 3px #0000003E;", backgroundColor: "#35488D", width: "56%" }}>SHARE</CButton>
                </CCol>

              </CRow>
            </CCard>
          </CCol>
          {/* ----------- */}
          <CCol xs="12">
            <CCard className="mt-5 p-5 share-section text-theme-blue"  >
              <CRow>
                <CCol >
                  <CCardImg src="https://cdn.pixabay.com/photo/2018/08/28/12/41/avatar-3637425_960_720.png" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "7px", objectFit: "cover" }} />
                </CCol>
                <CCol className="d-flex flex-column justify-content-center">
                  <h3 style={{ fontWeight: "bolder", whiteSpace: "nowrap", marginBottom: "8px" }}>Test title</h3>
                  <p className="text-nowrap">To suppress warnings specific.</p>
                </CCol>
                <CCol className="d-flex flex-column justify-content-center">
                  <h3 style={{ fontWeight: "bolder", whiteSpace: "nowrap", marginBottom: "8px" }}>Test title</h3>
                  <p className="text-nowrap">To suppress warnings specific.</p>
                </CCol>
                <CCol className="d-flex flex-column justify-content-center">
                  <h3 style={{ fontWeight: "bolder", whiteSpace: "nowrap", marginBottom: "8px" }}>Test title</h3>
                  <p className="text-nowrap">To suppress warnings specific.</p>
                </CCol>
                <CCol className="d-flex flex-column justify-content-center">
                  <h3 style={{ fontWeight: "bolder", whiteSpace: "nowrap", marginBottom: "8px" }}>Test title</h3>
                  <p className="text-nowrap">To suppress warnings specific.</p>
                </CCol>
              </CRow>
            </CCard>
          </CCol>

          {/* Info of patient */}

          {renderPaitentDetails()}
          {/* ----------- */}




          {/* Info of tabs */}
          <CCol xs="12">
            <CCard className="mt-5 p-5 share-section text-theme-blue"  >
              <CCardTitle className="text-left mt-2" style={{ marginBottom: "30px" }}><h3 className="round-title-style">CONSULATION NOTE</h3></CCardTitle>

              <CCardBody className="text-right p-0">
                <textarea class="form-control" id="exampleFormControlTextarea1" rows="5"></textarea>
                <CButton className="btn btn-primary btn-lg" style={{ textAlign: "center", borderRadius: "20px", boxShadow: "0px 3px 3px #0000003E;", backgroundColor: "#35488D", width: "13%" }}>SAVE</CButton>
              </CCardBody>
            </CCard>

          </CCol>
          {/* ----------- */}

        </CRow>
      </CCol>

    </CContainer>
  );
};

export default RoundConference;
`