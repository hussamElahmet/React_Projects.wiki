import React  from "react";
import { useSelector, useDispatch } from "react-redux";
import { CCol, CRow, CLabel, CSelect, CButton } from "@coreui/react";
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
          <CButton color="info" className="btn btn-primary btn-lg"  style={{ textAlign: "center", borderRadius: "20px", boxShadow: "0px 3px 3px #0000003E;", backgroundColor: "#35488D", width: "56%" }} onClick={onFilterCases}>
            filter
          </CButton>
        </CCol>
      </CRow>
      <CRow>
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
      </CRow>
      <CRow>
        {selectedCase && (
          <ConsultationNote
            selectedCase={selectedCase}
            caseType={caseType}
            selectedPatient={selectedPatient}
          />
        )}
      </CRow>
    </>
  );
};

export default OrganizerControls;
