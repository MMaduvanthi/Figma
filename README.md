# Ex08 Event Registration Web Application
## Date:11.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
page 1

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="screenshot" src="img/screenshot-2026-12-17-104049-2.png" />
<img class="logos" src="img/id8rbwvi7l-logos-1.png" />
<div class="text-wrapper" >MARATHON</div>
<img class="rectangle" src="img/rectangle-2.svg" />
<div class="div" >LOGIN</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >REGISTER</div></div>
</body>
</html>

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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

.android-medium {
  position: relative;
  width: 488px;
  height: 1050px;
  background-color: #ffffff;
}

.android-medium .screenshot {
  position: absolute;
  top: 0;
  left: 0;
  width: 488px;
  height: 1050px;
  aspect-ratio: 0.65;
  object-fit: cover;
}

.android-medium .logos {
  position: absolute;
  top: 53px;
  left: 21px;
  width: 467px;
  height: 123px;
  aspect-ratio: 3.86;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 241px;
  left: 100px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  position: absolute;
  top: 369px;
  left: 153px;
  width: 178px;
  height: 66px;
}

.android-medium .div {
  position: absolute;
  top: 380px;
  left: 188px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 507px;
  left: 118px;
  width: 242px;
  height: 71px;
  background-color: var(--iris-60);
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 521px;
  left: 156px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

:root {
  --iris-60: rgba(165, 166, 246, 1);
}

```

## OUTPUT:
![alt text](<Screenshot 2026-12-17 135344.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
