// If you want to override variables do it here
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
height: 665px;
background: #000000 0% 0% no-repeat padding-box;
border-radius: 20px;
opacity: 0.65;
}
.round-info{
  background-color: white ;box-shadow: 0px 3px 6px #adbfe8; border-radius: 23px;width: auto;margin: 2px;padding: 12px;height: auto
}
.participants {
  width: auto;
  height: 250px;
  background: #5f4545 0% 0% no-repeat padding-box;
  border-radius: 20px;
  opacity: 0.65;
}
// .test1{
//   width: 55px;height: 55px;border-radius: 50%;float: left;
// }
// .test2{
//   padding-left: 3%
// }
// .test3{
//   margin-left: 1%;margin-bottom: 4px;
// }
// .test4{
//   padding-left: 5%;white-space: nowrap;
// }
// .test5{
//   border-radius: 15px;box-shadow: 3px 2px 2px red
// }