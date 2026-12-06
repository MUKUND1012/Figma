# Figma
Ex08 Event Registration Web Application
Date:
AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:
Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using Anima plugin.

CODE:
html code:
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="event-registration" ><div class="event-story" ><div class="offscript-event" ><div class="poster-edition" ><p class="text-wrapper" >A GATHERING FOR THE CURIOUS</p>
<div class="div" >VOL. 01</div></div>
<div class="poster-headline" ><div class="text-wrapper-2" >Good things</div>
<div class="text-wrapper-3" >happen</div>
<div class="text-wrapper-4" >offscript.</div></div>
<div class="poster-date-and" ><div class="div-2" ><div class="text-wrapper-5" >18 / 06</div>
<div class="text-wrapper-6" >FRIDAY, 2027</div></div>
<div class="div-2" ><div class="div" >SAN FRANCISCO</div>
<div class="text-wrapper-7" >Ideas. People. Possibility.</div></div>
<div class="text-wrapper-8" >↗</div></div></div>
<div class="about-the-gathering" ><p class="text-wrapper-9" >Step out of your feed. Into something real.</p>
<p class="one-day-of-fresh" >One day of fresh perspectives, honest conversations, and unexpected connections. For designers, makers, and people who see things a little differently.</p></div>
<div class="event-essentials" ><div class="div-3" ><div class="text-wrapper-10" >WHEN</div>
<div class="text-wrapper-11" >Friday, June 18</div>
<p class="text-wrapper-12" >10:00 AM – 6:00 PM PDT</p></div>
<div class="div-3" ><div class="text-wrapper-10" >WHERE</div>
<div class="text-wrapper-11" >The Pearl</div>
<div class="text-wrapper-12" >San Francisco, CA</div></div></div></div>
<div class="registration-form" ><div class="registration" ><div class="registration-status" ><div class="REGISTRATION-IS-OPEN" >●&nbsp;&nbsp;REGISTRATION IS OPEN</div></div>
<div class="text-wrapper-13" >Find your people.</div>
<p class="a-little-inspiration" >A little inspiration. A lot of connection. Your seat awaits.</p></div>
<div class="selected-ticket" ><div class="ticket-description" ><div class="THE-FULL-EXPERIENCE" >◎&nbsp;&nbsp;THE FULL EXPERIENCE</div>
<div class="text-wrapper-14" >General admission</div>
<p class="all-sessions-lunch" >All sessions, lunch &amp; the after-hours social</p></div>
<div class="ticket-price" ><div class="text-wrapper-9" >$149</div>
<div class="text-wrapper-15" >per person</div></div></div>
<div class="your-details" ><div class="name-fields" ><div class="div-4" ><div class="text-wrapper-16" >First name *</div>
<div class="div-wrapper" ><div class="text-wrapper-17" >e.g. Alex</div></div></div>
<div class="div-4" ><div class="text-wrapper-16" >Last name *</div>
<div class="div-wrapper" ><div class="text-wrapper-17" >e.g. Morgan</div></div></div></div>
<div class="div-5" ><div class="text-wrapper-16" >Email address *</div>
<div class="div-wrapper" ><div class="text-wrapper-17" >you@example.com</div></div></div>
<div class="div-5" ><div class="text-wrapper-16" >Company or organization</div>
<div class="div-wrapper" ><p class="text-wrapper-17" >Where you make things happen</p></div></div>
<div class="div-5" ><div class="text-wrapper-16" >What brings you here?</div>
<div class="what-brings-you-here" ><div class="text-wrapper-17" >Select your creative corner</div>
<div class="text-wrapper-18" >⌄</div></div></div></div>
<div class="terms-consent" ><div class="unchecked-consent" ></div>
<p class="i-agree-to-the-terms" >I agree to the Terms of Service and Privacy Policy. Let’s make good things happen.</p></div>
<div class="registration-action" ><div class="reserve-my-spot" ><div class="text-wrapper-19" >Reserve my spot</div>
<div class="text-wrapper-20" >↗</div></div>
<p class="SECURE-CHECKOUT" >SECURE CHECKOUT&nbsp;&nbsp; ·&nbsp;&nbsp; INSTANT CONFIRMATION</p></div></div></div>
</body>
</html>
```
global.css:
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Instrument Serif-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Instrument Serif-Regular";
  src: local("Instrument Serif-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Instrument Serif-Italic", "weight": "400", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Instrument Serif-Italic";
  src: local("Instrument Serif-Italic");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
```
style.css:
```
.event-registration {
  display: flex;
  align-items: flex-start;
  gap: 76px;
  padding: 32px 72px 64px;
  position: relative;
}

.event-registration .event-story {
  flex-direction: column;
  width: 606px;
  gap: 24px;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.event-registration .offscript-event {
  display: flex;
  flex-direction: column;
  height: 530px;
  align-items: flex-start;
  padding: 36px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #bf482f;
  border-radius: 4px;
  overflow: hidden;
}

.event-registration .poster-edition {
  justify-content: space-between;
  flex: 0 0 auto;
  display: flex;
  align-items: flex-start;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.event-registration .text-wrapper {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #f8f5ef;
  font-size: 10px;
  letter-spacing: 1.2px;
  line-height: 14px;
  white-space: nowrap;
}

.event-registration .div {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #f8f5ef;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 14px;
  white-space: nowrap;
}

.event-registration .poster-headline {
  flex-direction: column;
  justify-content: center;
  flex: 1;
  flex-grow: 1;
  display: flex;
  align-items: flex-start;
  position: relative;
  align-self: stretch;
  width: 100%;
}

.event-registration .text-wrapper-2 {
  position: relative;
  width: fit-content;
  font-family: "Instrument Serif-Regular", Helvetica;
  font-weight: 400;
  color: #f8f5ef;
  font-size: 82px;
  letter-spacing: 0;
  line-height: 80.4px;
  white-space: nowrap;
}

.event-registration .text-wrapper-3 {
  position: relative;
  width: fit-content;
  font-family: "Instrument Serif-Italic", Helvetica;
  font-weight: 400;
  font-style: italic;
  color: #f8f5ef;
  font-size: 82px;
  letter-spacing: 0;
  line-height: 80.4px;
  white-space: nowrap;
}

.event-registration .text-wrapper-4 {
  position: relative;
  width: fit-content;
  font-family: "Instrument Serif-Regular", Helvetica;
  font-weight: 400;
  color: #f8f5ef;
  font-size: 96px;
  letter-spacing: 0;
  line-height: 94.1px;
  white-space: nowrap;
}

.event-registration .poster-date-and {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-registration .div-2 {
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  position: relative;
  flex: 0 0 auto;
}

.event-registration .text-wrapper-5 {
  margin-top: -1px;
  font-family: "Instrument Serif-Regular", Helvetica;
  color: #f8f5ef;
  font-size: 31px;
  line-height: 43.4px;
  position: relative;
  width: fit-content;
  font-weight: 400;
  letter-spacing: 0;
  white-space: nowrap;
}

.event-registration .text-wrapper-6 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #f8f5ef;
  font-size: 9px;
  letter-spacing: 1.08px;
  line-height: 12.6px;
  white-space: nowrap;
}

.event-registration .text-wrapper-7 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #f8f5ef;
  font-size: 11px;
  letter-spacing: 0;
  line-height: 15.4px;
  white-space: nowrap;
}

.event-registration .text-wrapper-8 {
  font-family: "Inter-Regular", Helvetica;
  color: #f8f5ef;
  font-size: 36px;
  line-height: 50.4px;
  position: relative;
  width: fit-content;
  font-weight: 400;
  letter-spacing: 0;
  white-space: nowrap;
}

.event-registration .about-the-gathering {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-registration .text-wrapper-9 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Instrument Serif-Regular", Helvetica;
  font-weight: 400;
  color: #342b28;
  font-size: 27px;
  letter-spacing: 0;
  line-height: 37.8px;
  white-space: nowrap;
}

.event-registration .one-day-of-fresh {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #766c63;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 19.6px;
}

.event-registration .event-essentials {
  gap: 40px;
  padding: 8px 0px 0px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.event-registration .div-3 {
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  position: relative;
  flex: 0 0 auto;
}

.event-registration .text-wrapper-10 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #766c63;
  font-size: 9px;
  letter-spacing: 1.08px;
  line-height: 12.6px;
  white-space: nowrap;
}

.event-registration .text-wrapper-11 {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #342b28;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 19.6px;
  white-space: nowrap;
}

.event-registration .text-wrapper-12 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #766c63;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 16.8px;
  white-space: nowrap;
}

.event-registration .registration-form {
  display: flex;
  flex-direction: column;
  gap: 22px;
  flex: 1;
  flex-grow: 1;
  align-items: flex-start;
  position: relative;
}

.event-registration .registration {
  display: flex;
  flex-direction: column;
  gap: 10px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  align-items: flex-start;
  position: relative;
}

.event-registration .registration-status {
  display: inline-flex;
  gap: 6px;
  padding: 5px 10px;
  flex: 0 0 auto;
  background-color: #e9eddf;
  border-radius: 20px;
  overflow: hidden;
  align-items: flex-start;
  position: relative;
}

.event-registration .REGISTRATION-IS-OPEN {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #50603f;
  font-size: 9px;
  letter-spacing: 0.45px;
  line-height: 12.6px;
  white-space: nowrap;
}

.event-registration .text-wrapper-13 {
  position: relative;
  width: fit-content;
  font-family: "Instrument Serif-Regular", Helvetica;
  font-weight: 400;
  color: #342b28;
  font-size: 51px;
  letter-spacing: 0;
  line-height: 56.1px;
  white-space: nowrap;
}

.event-registration .a-little-inspiration {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #766c63;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 18.2px;
}

.event-registration .selected-ticket {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  padding: 19px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #f8e8dc;
  border-radius: 10px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cf866c;
}

.event-registration .ticket-description {
  display: flex;
  align-items: flex-start;
  gap: 4px;
  flex: 1;
  flex-grow: 1;
  flex-direction: column;
  position: relative;
}

.event-registration .THE-FULL-EXPERIENCE {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #bf482f;
  font-size: 10px;
  letter-spacing: 0.5px;
  line-height: 14px;
  white-space: nowrap;
}

.event-registration .text-wrapper-14 {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #342b28;
  font-size: 16px;
  letter-spacing: 0;
  line-height: 22.4px;
  white-space: nowrap;
}

.event-registration .all-sessions-lunch {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #766c63;
  font-size: 11px;
  letter-spacing: 0;
  line-height: 15.4px;
  white-space: nowrap;
}

.event-registration .ticket-price {
  display: inline-flex;
  align-items: flex-end;
  flex: 0 0 auto;
  flex-direction: column;
  position: relative;
}

.event-registration .text-wrapper-15 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #766c63;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 14px;
  white-space: nowrap;
}

.event-registration .your-details {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 17px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-registration .name-fields {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-registration .div-4 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  position: relative;
  flex: 1;
  flex-grow: 1;
}

.event-registration .text-wrapper-16 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #342b28;
  font-size: 11px;
  letter-spacing: 0;
  line-height: 15.4px;
  white-space: nowrap;
}

.event-registration .div-wrapper {
  padding: 14px;
  background-color: #fffdfa;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid;
  border-color: #ddd6cc;
  display: flex;
  align-items: flex-start;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-registration .text-wrapper-17 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #9a9085;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 16.8px;
  white-space: nowrap;
}

.event-registration .div-5 {
  flex-direction: column;
  gap: 8px;
  display: flex;
  align-items: flex-start;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-registration .what-brings-you-here {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  padding: 14px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #fffdfa;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid;
  border-color: #ddd6cc;
}

.event-registration .text-wrapper-18 {
  font-family: "Inter-Regular", Helvetica;
  color: #766c63;
  font-size: 14px;
  line-height: 19.6px;
  position: relative;
  width: fit-content;
  font-weight: 400;
  letter-spacing: 0;
  white-space: nowrap;
}

.event-registration .terms-consent {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-registration .unchecked-consent {
  position: relative;
  width: 15px;
  height: 15px;
  background-color: #fffdfa;
  border-radius: 3px;
  border: 1px solid;
  border-color: #b3a798;
}

.event-registration .i-agree-to-the-terms {
  position: relative;
  flex: 1;
  margin-top: -1px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #766c63;
  font-size: 10px;
  letter-spacing: 0;
  line-height: 14px;
}

.event-registration .registration-action {
  display: flex;
  flex-direction: column;
  gap: 11px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  align-items: flex-start;
  position: relative;
}

.event-registration .reserve-my-spot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 17px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #bf482f;
  border-radius: 6px;
  overflow: hidden;
}

.event-registration .text-wrapper-19 {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #fffdfa;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 19.6px;
  white-space: nowrap;
}

.event-registration .text-wrapper-20 {
  margin-top: -1px;
  font-family: "Inter-Regular", Helvetica;
  color: #fffdfa;
  font-size: 18px;
  line-height: 25.2px;
  position: relative;
  width: fit-content;
  font-weight: 400;
  letter-spacing: 0;
  white-space: nowrap;
}

.event-registration .SECURE-CHECKOUT {
  position: relative;
  width: fit-content;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #766c63;
  font-size: 9px;
  letter-spacing: 0.54px;
  line-height: 12.6px;
  white-space: nowrap;
}
```
OUTPUT:

<img width="1802" height="1065" alt="Screenshot 2026-12-06 175715" src="https://github.com/user-attachments/assets/9ce3873a-c04a-4231-8da3-2d1fb6f6a5b5" />

RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
