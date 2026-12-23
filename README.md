<div align="center">

<!-- 3D-style animated hero text -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=3000&pause=900&color=FFD54F&center=true&vCenter=true&width=900&lines=MHT-CET+College+Predictor;Find+Your+Engineering+Future;AI-Powered+College+Discovery">
  <img alt="MHT-CET College Predictor" src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=3000&pause=900&color=F59E0B&center=true&vCenter=true&width=900&lines=MHT-CET+College+Predictor;Find+Your+Engineering+Future;AI-Powered+College+Discovery">
</picture>

<br/>

<h3>
  <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Graduation%20Cap.png" width="32"/>
  Discover the right engineering college in Maharashtra
  <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="32"/>
</h3>

<p>
  <a href="https://streamlit.io/"><img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/></a>
  <a href="https://ai.google.dev/"><img src="https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini"/></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Maharashtra-FF9933?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Maharashtra"/>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&height=130&section=header&color=0:111827,100:F59E0B&text=Choose%20Smart%20.%20Study%20Better&fontSize=28&fontColor=FFD54F&fontAlignY=38&animation=twinkling">
  <img width="100%" alt="Animated header" src="https://capsule-render.vercel.app/api?type=waving&height=130&section=header&color=0:111827,100:F59E0B&text=Choose%20Smart%20.%20Study%20Better&fontSize=28&fontColor=FFD54F&fontAlignY=38&animation=twinkling"/>
</picture>

</div>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Compass.png" width="28"/> Overview

**MHT-CET College Predictor** is an interactive Streamlit application that combines:

- MHT-CET percentile
- Caste/category
- Preferred Maharashtra district
- LINK:https://mhtcet.streamlit.app/

Gemini analyzes these inputs and returns realistic engineering college and branch suggestions.

<div align="center">

| `🎯 Percentile` | `🏷️ Category` | `📍 District` | `🤖 Gemini AI` |
|:---:|:---:|:---:|:---:|
| Enter or adjust | Choose one | Select your area | Generate matches |

</div>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Sparkles.png" width="28"/> Features

```text
╔══════════════════════════════════════════════════════════╗
║  ✦ Synced percentile slider and exact-value input         ║
║  ✦ SC, ST, OBC, General, EWS, and SEBC categories         ║
║  ✦ All 34 Maharashtra districts                            ║
║  ✦ AI-generated college and branch recommendations         ║
║  ✦ Glassmorphism UI with an immersive background          ║
║  ✦ Session state that preserves selections                ║
╚══════════════════════════════════════════════════════════╝
```

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Telescope.png" width="28"/> Prediction Flow

```mermaid
flowchart LR
    A([🎓 MHT-CET Percentile]) --> D{Prediction Engine}
    B([🏷️ Category]) --> D
    C([📍 Maharashtra District]) --> D
    D --> E([🤖 Gemini AI])
    E --> F([🏛️ College Suggestions])
    E --> G([⚙️ Branch Suggestions])
    F --> H([✅ Student Decision])
    G --> H

    style D fill:#F59E0B,stroke:#FFD54F,color:#111827
    style E fill:#4285F4,stroke:#8AB4F8,color:#FFFFFF
    style H fill:#10B981,stroke:#6EE7B7,color:#FFFFFF
```

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Hammer%20and%20Wrench.png" width="28"/> Tech Stack

| Technology | Role |
|---|---|
| ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) | Interactive web interface |
| ![Google Gemini](https://img.shields.io/badge/Gemini-4285F4?logo=googlegemini&logoColor=white) | College prediction engine |
| ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) | Application logic |
| ![python-dotenv](https://img.shields.io/badge/python--dotenv-ECD53F?logo=dotenv&logoColor=black) | Environment variable loading |

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/File%20Folder.png" width="28"/> Project Structure

```text
Collage_Predictor/
├── app.py               # Streamlit application
├── 43a3d292.jpg         # Full-screen background
├── .env                 # Local Gemini API key
├── .gitignore           # Ignored local files
└── README.md            # Project documentation
```

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Gear.png" width="28"/> Requirements

- Python 3.11 or newer
- A Google Gemini API key
- Internet connection

Python packages:

```text
streamlit
google-genai
python-dotenv
```

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Travel%20and%20places/Rocket.png" width="28"/> Quick Start

### 1. Clone the repository

```powershell
git clone https://github.com/Shreyash-Loop69-gif/FIRST_APP.git
cd FIRST_APP
```

### 2. Create a virtual environment

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
pip install streamlit google-genai python-dotenv
```

### 4. Configure Gemini

Create `.env` in the project root:

```dotenv
GEMINI_API_KEY=your_api_key_here
```

> [!WARNING]
> Never share or commit your API key. The `.env` file is included in `.gitignore`.

### 5. Launch the app

```powershell
streamlit run app.py
```

Open **http://localhost:8501** in your browser.

Alternative launch command:

```powershell
python -m streamlit run app.py
```

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Oncoming%20Fist.png" width="28"/> How to Use

<table>
  <tr>
    <td align="center"><h3>1</h3><strong>Set Percentile</strong><br/>Use the slider or exact input.</td>
    <td align="center"><h3>2</h3><strong>Select Category</strong><br/>Choose SC, ST, OBC, General, EWS, or SEBC.</td>
  </tr>
  <tr>
    <td align="center"><h3>3</h3><strong>Select District</strong><br/>Choose a preferred Maharashtra district.</td>
    <td align="center"><h3>4</h3><strong>Predict Colleges</strong><br/>Review the AI-generated recommendations.</td>
  </tr>
</table>

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Electric%20Plug.png" width="28"/> Gemini Configuration

The app loads `GEMINI_API_KEY` through `python-dotenv` and uses the following generation settings:

| Setting | Value |
|---|---|
| Model | `gemini-3.5-flash-lite` |
| Temperature | `0.3` |
| Maximum output | `2048` tokens |

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Symbols/Warning.png" width="28"/> Important

> [!CAUTION]
> AI-generated suggestions are informational only. Always verify colleges, branches, CAP rounds, cutoffs, reservations, and eligibility using the latest official MHT-CET and Maharashtra admission data.

## <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Light%20Bulb.png" width="28"/> Future Improvements

- [ ] Rank and compare colleges
- [ ] Add branch filters
- [ ] Store recent predictions
- [ ] Add an official cutoff data source
- [ ] Export results to PDF
- [ ] Improve mobile responsiveness

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:111827,100:F59E0B&animation=twinkling">
  <img width="100%" alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:111827,100:F59E0B&animation=twinkling"/>
</picture>

### ⭐ If this project helped you, give it a star!

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=20&duration=3000&pause=1000&color=F59E0B&center=true&vCenter=true&width=600&lines=Plan+Wisely;Choose+Confidently;Build+Your+Future" alt="Animated footer"/>

</div>
