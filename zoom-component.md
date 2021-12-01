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
