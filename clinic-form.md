import React, { useEffect, useState } from "react";
import { useForm, Controller } from "react-hook-form";
import i18next from "i18next";
import "../../../scss/style.scss";
import {
  CCol,
  CRow,
  CFormGroup,
  CLabel,
  CInput,
  CForm,
  CCard,
  CCardBody,
  CCardHeader,
  CSelect,
  CCardTitle,
  CInputRadio,
  CContainer,
} from "@coreui/react";
import DatePicker from "react-datepicker";
import { parseISO } from "date-fns";
import Select from "react-select";

import RenderSelectOptions from "views/partials/RenderSelectOptions";
import { CLINIC_TYPE_PHYSICAL, CLINIC_TYPE_VIRTUAL } from "constants/clinic";
import ClinicOccurrences from "./ClinicOccurrences";
import { FormCardFooter } from "../../pages/partials/partials";

const Clinic = ({
  onSubmit,
  clinic,
  levels,
  specialties,
  time_units,
  hospitals,
  lable,
  handleSpecialtyChange,
  handleLevelChange,
  handlSpokeChange,
  doctors,
  coordinators,
}) => {
  let defaultValues = {};
  if (clinic) {
    defaultValues = {
      ...clinic,
      start_date: parseISO(clinic.start_date),
      end_date: clinic.end_date ? parseISO(clinic.end_date) : null,
    };
  }
  const { register, handleSubmit, control, setValue } = useForm({
    mode: "onBlur",
    defaultValues,
  });
  const [clinicType, setClinicType] = useState(false);
  const handelOnchange = (e) => {
    setClinicType(e.target.value === CLINIC_TYPE_PHYSICAL);
  };

  const renderAddress = () => {
    if (clinicType || (clinic && clinic.type === CLINIC_TYPE_PHYSICAL)) {
      return (
        <CCol md="3">
          <CLabel className="labels" htmlFor="address">Address</CLabel>
          <CInput id="address" name="address" innerRef={register} />
        </CCol>
      );
    }
    return "";
  };

  useEffect(() => {
    if (
      !clinic ||
      (clinic && clinic.coordinators && !clinic.coordinators.length)
    ) {
      setValue("coordinators", coordinators);
    }
  }, [coordinators, clinic, setValue]);

  return (
    <>
      <CRow >
        <CCol xs="12">
          <CForm onSubmit={handleSubmit(onSubmit)} className="form-horizontal">
            <CContainer>
              <CRow style={{ width: "1470px" }}>
                <CCol xxl="3">

                  <CLabel className="labels">{i18next.t("location")}</CLabel>
                  <CSelect
                    custom
                    name="hospital_id"
                    id="hospital_id"
                    innerRef={register}
                    onChange={handlSpokeChange}
                  >
                    <option key="0" selected disabled>
                      {i18next.t("Select Location")}
                    </option>
                    {RenderSelectOptions(hospitals)}
                  </CSelect>


                  <CLabel className="labels">Clinc Specialty</CLabel>
                  <CSelect
                    custom
                    name="specialty_id"
                    id="specialty_id"
                    onChange={handleSpecialtyChange}
                    innerRef={register}
                  >
                    <option key="0" selected disabled>
                      Select Specialty
                    </option>
                    {RenderSelectOptions(specialties)}
                  </CSelect>

                  <CLabel className="labels">Experience</CLabel>
                  <CSelect
                    custom
                    name="level_id"
                    id="level_id"
                    innerRef={register}
                    onChange={handleLevelChange}
                  >
                    <option key="0" selected disabled>
                      Select Experience
                    </option>
                    {RenderSelectOptions(levels)}
                  </CSelect>


                  <CLabel className="labels" htmlFor="price">Price</CLabel>
                  <CInput
                    type="number"
                    id="price"
                    name="price"
                    innerRef={register}
                  />



                  <CLabel className="labels">Coordinator</CLabel>
                  <Controller
                    control={control}
                    id="drug"
                    name="coordinators"
                    cacheOptions
                    autocomplete
                    isMulti
                    options={coordinators}
                    getOptionLabel={(option) => option.name}
                    getOptionValue={(option) => option.id}
                    as={Select}
                  />




                  <CLabel className="labels">Start Date</CLabel>
                  <br/>
                  <Controller
                    control={control}
                    name="start_date"
                    valueName="selected"
                    render={(props) => (
                      <DatePicker
                        className="form-control pb-3"
                        onChange={(e) => props.onChange(e)}
                        selected={props.value}
                        dateFormat="yyyy-MM-dd"
                      />
                    )}
                  />
            <CLabel className="labels">End Date</CLabel>
            <br/>
                  <Controller
                    control={control}
                    name="end_date"
                    valueName="selected"
                    render={(props) => (
                      <DatePicker
                        className="form-control"
                        onChange={(e) => props.onChange(e)}
                        selected={props.value}
                        dateFormat="yyyy-MM-dd"
                      />
                    )}
                  />




                  <h3>Follow up:</h3>
                  <CLabel className="labels" htmlFor="follow_up_price">Follow up price</CLabel>
                  <CInput
                    type="number"
                    id="follow_up_price"
                    name="follow_up_price"
                    innerRef={register}
                  />



                  <CLabel className="labels" htmlFor="follow_up_period">Follow up period</CLabel>
                  <CInput
                    type="number"
                    id="follow_up_period"
                    name="follow_up_period"
                    innerRef={register}
                  />



                  <CLabel className="labels">Follow up Unit</CLabel>
                  <CSelect
                    custom
                    name="follow_up_unit"
                    id="follow_up_unit"
                    innerRef={register}
                  >
                    {RenderSelectOptions(time_units)}
                  </CSelect>






                </CCol>
                <CCol xxl="3">









                  <CLabel className="labels">Doctor</CLabel>
                  <CSelect
                    custom
                    name="doctor_id"
                    id="doctor_id"
                    innerRef={register}
                  >
                    {RenderSelectOptions(doctors)}
                  </CSelect>











               

                  <h4>Clinic Cancellation Tolerance:</h4>
                  <CLabel className="labels" htmlFor="physician_cancellation_tolerance">
                    Physician
                  </CLabel>
                  <CInput
                    type="number"
                    id="physician_cancellation_tolerance"
                    name="physician_cancellation_tolerance"
                    innerRef={register}
                  />

                  <CLabel className="labels">Physician Unit</CLabel>
                  <CSelect
                    custom
                    name="physician_tolerance_unit"
                    id="physician-unit"
                    innerRef={register}
                  >
                    {RenderSelectOptions(time_units)}
                  </CSelect>
                  <CLabel className="labels" htmlFor="patient_cancellation_tolerance">
                    patient
                  </CLabel>
                  <CInput
                    type="number"
                    id="patient_cancellation_tolerance"
                    name="patient_cancellation_tolerance"
                    innerRef={register}
                  />

                  <CLabel className="labels">Patient Unit</CLabel>
                  <CSelect
                    custom
                    name="patient_tolerance_unit"
                    id="patient-unit"
                    innerRef={register}
                  >
                    {RenderSelectOptions(time_units)}
                  </CSelect>




                  <CLabel className="labels">Clinic Type</CLabel>
                  <br/><br/>
                  <CFormGroup variant="custom-radio" inline>
                    <CInputRadio
                      custom
                      id="virtual"
                      name="type"
                      value={CLINIC_TYPE_VIRTUAL}
                      innerRef={register}
                      onClick={(e) => handelOnchange(e)}
                    />
                    <CLabel variant="custom-checkbox" htmlFor="virtual">
                      Virtual
                    </CLabel>
                  </CFormGroup>
                  <CFormGroup variant="custom-radio" inline>
                    <CInputRadio
                      custom
                      id="physical"
                      name="type"
                      value={CLINIC_TYPE_PHYSICAL}
                      innerRef={register}
                      onClick={(e) => handelOnchange(e)}
                    />
                    <CLabel  variant="custom-checkbox" htmlFor="physical">
                      Physical
                    </CLabel>
                  </CFormGroup>
                  <CFormGroup row>{renderAddress()}</CFormGroup>

                  <h3>Clinic last appointment:</h3>

                  <CLabel className="labels" htmlFor="last_appointment_tolerance">
                    Physician
                  </CLabel>
                  <CInput
                    type="number"
                    id="last_appointment_tolerance"
                    name="last_appointment_tolerance"
                    innerRef={register}
                  />


                  <CLabel className="labels">Physician Unit</CLabel>
                  <CSelect
                    custom
                    name="last_appointment_unit"
                    id="last-appointment-unit"
                    innerRef={register}
                  >
                    {RenderSelectOptions(time_units)}
                  </CSelect>

                </CCol>
                <CCol xxl="6" className="workingHoures">
                  <ClinicOccurrences register={register} clinic={clinic} />
                </CCol>
              </CRow>
            </CContainer>
          </CForm>
        </CCol>
      </CRow>
    </>
  );
};

export default Clinic;
