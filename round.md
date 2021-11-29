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

// delete after edit 
import { fetchRound, startRound } from "actions/rounds/rounds";
import { FETCH_ROUND } from "actions/rounds/types";
import { ROUND_STATUS_SCHEDULED, ROUND_STATUS_STARTED } from "constants/constants";
import CIcon from "@coreui/icons-react";
import { cilLocationPin, cilScreenDesktop } from "@coreui/icons";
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
          </CCol>
          <CCol xs="4" style={{ height: "auto", width: "auto" }} className="m-0 p-0">
            <CCol xs="12" className="round-info" >
              <CCard className="border-0">
                <h3 className="text-left font-bold m-0 mt-2 " style={{ fontSize: "x-large", opacity: "1", color: "#35488D" }}>Round Info</h3>
                <CCardSubtitle className="text-left" style={{ fontSize: "medium", opacity: "1", color: "#35488D", letterSpacing: "0px", marginTop: "4px" }}>The impact of phisic round on the attiude of medical students towwards phyisic as and career</CCardSubtitle>
                <div className="d-flex" style={{marginTop:"20px"}}>
                  <CCardImg src="https://picsum.photos/200/300?random=1" style={{ width: "60px", height: "60px", borderRadius: "50%", marginTop: "3px" }} />
                  <div className="mt-3" >
                  <h3 className="font-bold" style={{paddingLeft:"14px",fontSize:"15px",textAlign:"left"}}>Ahmed shaban</h3>
                  <p style={{paddingLeft:"14px",fontSize:"15px",textAlign:"left"}}>Oginizer</p>
                  <h3 className="font-bold" style={{paddingLeft:"14px",fontSize:"15px",textAlign:"left"}}>Time</h3>
                  <p style={{paddingLeft:"14px",fontSize:"15px",textAlign:"left"}}>09:00 AM - 08:30 PM</p>
                  <CButton className="btn btn-danger mb-5 text-center item-align-center" style={{boxShadow:"0px 2px 3px red",borderRadius:"20px"}} >RoundInfo</CButton>
                  </div>

                </div>


              </CCard>



            </CCol>
            <CCol xs="12" className="participants">
            </CCol>
          </CCol>

          {/* share a case */}
          <CCol xs="12">
            <CCard className="text-theme-blue p-4 clinic-card mt-5">
              <CCardBody className="p-0">
                <CRow className="align-items-center justify-content-between">
                  <CCol>
                    <CRow className="align-items-center">
                      <CCol className="d-flex flex-column">
                        <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">
                          DATE
                        </CCardTitle>
                        <CCardSubtitle className="clinic-subtitle float-left w-fcontent">
                          test
                        </CCardSubtitle>
                      </CCol>
                      <CCol className="d-flex flex-column">
                        <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">TIME</CCardTitle>
                        <CCardSubtitle className="clinic-subtitle float-left w-fcontent">
                          test2
                        </CCardSubtitle>
                      </CCol>
                      <CCol className="d-flex flex-column">
                        <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">Spoker</CCardTitle>
                        <CCardSubtitle className="clinic-subtitle float-left w-fcontent">
                          test3
                        </CCardSubtitle>
                      </CCol>
                      <CCol className="d-flex flex-column">
                        <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">Unit</CCardTitle>
                        <CCardSubtitle className="clinic-subtitle float-left w-fcontent">
                          test4
                        </CCardSubtitle>
                      </CCol>
                      <CCol className="d-flex flex-column">
                        <CRow>
                          <CCol xs="auto" className="d-flex flex-column">

                          </CCol>
                          <CCol xs="auto" className="d-flex flex-column p-0">
                            <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">TYPE</CCardTitle>
                            <CCardSubtitle className="clinic-subtitle float-left w-fcontent">test6</CCardSubtitle>
                          </CCol>
                        </CRow>
                      </CCol>
                      <CCol className="d-flex flex-column">

                        <CButton
                          color="dark"
                          onClick={() => history.push("/rounds/my-rounds")}
                        >
                          Cancel
                        </CButton>
                      </CCol>
                    </CRow>
                  </CCol>
                </CRow>
              </CCardBody>
            </CCard>
          </CCol>
          {/* ----------- */}



          {/* Info of patient */}
          <CCol xs="12">
            <CCard className="text-theme-blue p-4 clinic-card mt-5">
              <CCardBody className="p-0">
                <CRow className="align-items-center justify-content-between">
                  <CCol>
                    <CRow className="align-items-center">
                      <CCol className="d-flex flex-column">
                        <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">
                          DATE
                        </CCardTitle>
                        <CCardSubtitle className="clinic-subtitle float-left w-fcontent">
                          test
                        </CCardSubtitle>
                      </CCol>
                      <CCol className="d-flex flex-column">
                        <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">TIME</CCardTitle>
                        <CCardSubtitle className="clinic-subtitle float-left w-fcontent">
                          test2
                        </CCardSubtitle>
                      </CCol>
                      <CCol className="d-flex flex-column">
                        <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">Spoker</CCardTitle>
                        <CCardSubtitle className="clinic-subtitle float-left w-fcontent">
                          test3
                        </CCardSubtitle>
                      </CCol>
                      <CCol className="d-flex flex-column">
                        <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">Unit</CCardTitle>
                        <CCardSubtitle className="clinic-subtitle float-left w-fcontent">
                          test4
                        </CCardSubtitle>
                      </CCol>
                      <CCol className="d-flex flex-column">
                        <CRow>
                          <CCol xs="auto" className="d-flex flex-column">
                            test5
                          </CCol>
                          <CCol xs="auto" className="d-flex flex-column p-0">
                            <CCardTitle className="clinic-title avh-font-bold float-left w-fcontent">TYPE</CCardTitle>
                            <CCardSubtitle className="clinic-subtitle float-left w-fcontent">test6</CCardSubtitle>
                          </CCol>
                        </CRow>
                      </CCol>
                      <CCol className="d-flex flex-column">

                        <CButton
                          color="dark"
                          onClick={() => history.push("/rounds/my-rounds")}
                        >
                          Cancel
                        </CButton>
                      </CCol>
                    </CRow>
                  </CCol>
                </CRow>
              </CCardBody>
            </CCard>
          </CCol>
          {/* ----------- */}




          {/* Info of tabs */}
          <CCol xs="12">
            <CRow>
              <CCol>
                <CCard className="card-3d">
                  <CCardBody>
                    <CRow>
                      <CCol xs="12">

                      </CCol>
                    </CRow>
                  </CCardBody>
                </CCard>
                <CCard className="card-3d">
                  {/* <CallsSection episodeId={episodeId} episode={episode} /> */}
                  <CCardBody className="p-0">
                    <CRow>
                      <CCol md="12">

                      </CCol>
                    </CRow>
                  </CCardBody>
                </CCard>
              </CCol>
            </CRow>

          </CCol>
          {/* ----------- */}

        </CRow>
      </CCol>

    </CContainer>
  );
};

export default RoundConference;