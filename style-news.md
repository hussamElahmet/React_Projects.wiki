`
// If you want to override variables do it here
@import "variables";
 
// Import CoreUI styles
@import "~@coreui/coreui/scss/coreui.scss";
 
// If you want to add something do it here
@import "custom";
 
.nav-container .nav-item {
  margin-top      : 3%;
  border-radius   : 10px;
  background-color: #ebedef !important;
  color           : black;
}
 
.nav-container {
  margin: 3% 0 5% 0;
}
 
.c-main {
  background: transparent linear-gradient(180deg, #DDE7FF 0%, #E8EFFF 60%, #F2F6FF 93%, #F2F6FF 100%) 0% 0% no-repeat padding-box;
}
 
.text-theme-blue {
  color: #35488D;
}
 
.card-3d {
  box-shadow   : 0px 3px 6px #ADBFE8;
  border-radius: 23px;
  opacity      : 0.95;
}
 
a.active.nav-link {
  background-color: #fefefe !important;
  color           : #35488D !important;
  background      : transparent linear-gradient(180deg, #FF984326 0%, #FF984300 100%) 0% 0% no-repeat padding-box;
  opacity         : 1;
  border          : none;
  border-bottom   : 2px solid #FDA154 !important;
}
 
thead {
  background-color: #35488D;
  color           : #ffffff;
}
 
table th:first-child {
  border-radius: 20px 0 0 0;
}
 
table th:last-child {
  border-radius: 0 20px 0 0;
}
 
.table th,
.table td {
  border-top-color   : transparent;
}
 
.table-striped tbody tr:nth-of-type(odd) {
  background: #ffffff 0% 0% no-repeat padding-box;
}
 
.table-striped tbody tr:nth-of-type(even) {
  background: #F2F6FF 0% 0% no-repeat padding-box;
}
 
.table-min-height {
  padding-bottom: 200px !important;
}
 
.avh-btn {
  background   : #35488D 0% 0% no-repeat padding-box;
  box-shadow   : 0px 4px 4px #30c5b629;
  border-radius: 31px;
 
}
 
.avh-btn-sticky {
  position     : sticky;
  top          : 20rem;
  z-index      : 1040;
  margin-top   : 1.5rem;
  margin-bottom: 1.5rem;
}
 
.discharge-icon {
  transform  : rotate(180deg);
  display    : inline-block;
  font-size  : small;
  font-weight: bold;
}
 
.avh-font-bold {
  font-weight: 600 !important;
}
 
.create-new-btn-absolute {
  position: absolute;
  left    : 0;
  right   : 0;
  bottom  : -35px;
  z-index : 2;
}
 
.avh-bg-dark {
  background-color: #464646;
}
 
.avh-new-btn-width {
  width: 415px;
}
 
/**************/
 
.create-button {
  background-color: #30C5B6 !important;
  padding         : 1.1em !important;
  border-radius   : 31px !important;
  box-shadow      : 0px 4px 4px #30C5B629;
  border          : none !important;
}
 
.table-title {
  color         : #35488D;
  text-transform: uppercase;
  font-size     : 25px;
  font-weight   : 600;
}
 
.action-toggle.dropdown-toggle::after {
  display: none;
}
 
.action-toggle.dropdown-toggle {
  background-color: transparent !important;
  border          : none !important;
  box-shadow      : none !important;
}
 
.advanced-search {
  background-color: #3F5192;
  border-radius   : 31px !important;
  border          : none !important;
  color           : white !important;
  height          : 40px !important;
  margin          : 0 !important;
}
 
.advanced-search:hover {
  background-color: #3F5192 !important;
}
 
.search-input {
  border: 1px solid #707070;
  color : #35488D;
  height: 40px !important;
}
 
.search-input::placeholder {
  color: #35488D;
}
 
.search-wrap {
  position: relative;
}
 
.search-icon {
  position : absolute;
  top      : 50%;
  right    : 10px;
  left     : auto;
  transform: translateY(-50%);
}
 
html[dir="rtl"] .search-icon {
  position : absolute;
  top      : 50%;
  left     : 10px;
  right    : auto;
  transform: translateY(-50%);
}
 
.avatar-img {
  border-radius: 100%;
  box-shadow   : 0 0 9px 0px #00000036;
}
 
/**************/
 
.main-header {
  margin-right: auto;
}
 
html[dir=rtl] .main-header {
  margin-right: unset;
  margin-left : auto;
 
}
 
.main-header li {
  height   : 100%;
  min-width: 130px;
}
 
.main-header li a {
  height         : 100%;
  width          : 100%;
  justify-content: center;
  text-transform : uppercase;
}
 
.main-header-active {
  background   : transparent linear-gradient(180deg, #FF984326 0%, #FF984300 100%) 0% 0% no-repeat padding-box;
  opacity      : 1;
  border       : none;
  border-bottom: 2px solid #FDA154 !important;
}
 
/*************/
.c-header-nav-items .c-icon {
  color: #3F5192 !important;
  ;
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
  color           : #fff !important
}
 
.c-sidebar .c-sidebar-nav-link:hover,
.c-sidebar .c-sidebar-nav-dropdown-toggle:hover .c-sidebar-nav-icon {
  color: #fff !important
}
 
.c-sidebar .c-sidebar-minimizer {
  background-color: #3f5192bd !important;
}
 
.c-sidebar .c-sidebar-nav-link.c-active,
.c-sidebar .c-active.c-sidebar-nav-dropdown-toggle {
  background-color: #3f5192 !important;
  color           : #fff !important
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
  box-shadow: inset 0 0 6px #FDA154;
}
 
.case-tab-wrap::-webkit-scrollbar-thumb {
  background-color: #FDA154;
  outline         : 1px solid #FDA154;
}
 
.case-tab {
  width         : max-content;
  padding-bottom: 1rem;
}
 
.sidebar-tabs-wrap {
  background-color: #F2F6FF;
}
 
.sidebar-tabs .nav-link {
  width: 100%;
}
 
.sidebar-tabs a.active.nav-link {
  font-size    : 1.1rem;
  color        : #3F5192 !important;
  background   : #fff !important;
  border-bottom: none !important;
}
 
.c-header.c-header-fixed {
  z-index: 1;
}
 
.loginLogo{
  width: 313px;
  height: 80px;
  object-fit: fill;
  top: 175px;
  left: 265px;
 
}
.formStyle{
  padding-right: 64px;
    padding-left: 64px;
    padding-bottom:40px;
}
.loginText{
top: 250px;
text-align: center;
font: normal normal medium 24px/29px Helvetica Neue;
letter-spacing: 0px;
color: #35488D;
opacity: 1;
}
.cardStyle{
  padding-right: 65px;
  padding-left: 65px;
  padding-bottom: 126px;
}
.loginButton {
  top: 684px;
left: 210px;
width: inherit;
height: 50px;
background: #3F5192 0% 0% no-repeat padding-box;
border-radius: 31px;
opacity: 1;
}
.docktorImage{
height: 100%;
object-fit: fill;
}
.workingHoures{
border: 2px solid #35488D;
border-radius: 10px;
opacity: 0.95;
padding: inherit;
width: fit-content;
max-width: inherit;
}
.occurenceStyle{
  margin: auto;
  margin-bottom: 13px;
}
.occurrencesheader{
  margin:0px;
  margin-bottom: 2px;
  flex: none;
  max-width: none;
  padding-left: 5px;
}
.labels
{
  top: 234px;
left: 228px;
width: 125px;
height: 17px;
text-align: center;
font: normal normal medium 14px/17px Helvetica Neue;
letter-spacing: 0px;
color: #35488D;
text-transform: uppercase;
opacity: 1;
display: inline;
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
height: 624px;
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