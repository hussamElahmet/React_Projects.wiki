import React from "react";
import { CCol, CFormGroup, CInput, CSwitch, CCardTitle } from "@coreui/react";
import { DAYS } from "constants/clinic";
import "../../../scss/style.scss";

const ClinicOccurrences = ({ register }) => {
  const renderTime = (item, type) => (
    <CInput
      type="time"
      id={type}
      name={`${item}_${type}`}
      innerRef={register}
    />
  );

  const renderSlotTime = (item) => (
    <CInput type="number" name={`${item}_slot_time`} innerRef={register} />
  );

  const Rows = DAYS.map((item) => (
    <CFormGroup row className="bg-light py-3 occurenceStyle" key={item}>
      <CCol md="2" style={{ textTransform: "capitalize" }}>
        {item}
      </CCol>
      <CCol md="1">
        <CSwitch
          name={item}
          className="mr-1"
          color="primary"
          shape="pill"
          innerRef={register}
        />
      </CCol>
      <CCol md="2" style={{width:"fit-content"}}>{renderTime(item, "from")}</CCol>
      <CCol md="2"   style={{width:"fit-content"}}>{renderTime(item, "to")}</CCol>
      <CCol md="2">{renderSlotTime(item)}</CCol>
    </CFormGroup>
  ));
  return (
    <>
      <CFormGroup row>
        <CCol>
          <CCardTitle>Clinic occurrences:</CCardTitle>
        </CCol>
      </CFormGroup>
      <CFormGroup row className="bg-secondary py-3 occurrencesheader">
        <CCol md="2">Day</CCol>
        <CCol md="1">Active</CCol>
        <CCol md="2">From</CCol>
        <CCol md="2">To</CCol>
        <CCol md="2">Min. Slot Time</CCol>
        <CCol md="2">Actions</CCol>
      </CFormGroup>
      {Rows}
    </>
  );
};

export default ClinicOccurrences;
