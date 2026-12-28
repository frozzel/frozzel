<div>
<a href="https://linkedin.com/in/dennis-hickox-1b0a10227"><img src="https://github.com/frozzel/frozzel/blob/4fa065289f7dc1bf57ee5a1d4b970f1616e5fc26/Purple%20and%20Red%20Neon%20Game%20Youtube%20Intro.gif" align="center" width="100%"></a></div>

<h2 align="center">AI &amp; Full-Stack Developer · Python · LLMs · RAG · Node.js</h2>

<p align="center">
I build AI that works for real businesses: AI voice assistants that talk with customers and capture leads, RAG apps that answer from your own documents, LLM pipelines that create and publish on autopilot, and the APIs that tie it all into the tools a business already runs on.<br>
30 years in restaurants taught me to start with the customer's problem and ship.
</p>

<p align="center">
<a href="https://cyrusgroupinnovations.com"><img src="https://img.shields.io/badge/Live_AI_Demo-2DD4BF.svg?style=for-the-badge&logo=OpenAI&logoColor=black"></a>
<a href="mailto:frozzel@me.com"><img src="https://img.shields.io/badge/Email_Me-EA4335.svg?style=for-the-badge&logo=Gmail&logoColor=white"></a>
<a href="https://linkedin.com/in/dennis-hickox-1b0a10227"><img src="https://img.shields.io/badge/LinkedIn-0A66C2.svg?style=for-the-badge&logo=LinkedIn&logoColor=white"></a>
<a href="https://drive.google.com/file/d/1pVEx7_QXj_f51WvjgCYY0ATrvGv4t_gu/view"><img src="https://img.shields.io/badge/IBM_AI_Developer-054ADA.svg?style=for-the-badge&logo=IBM&logoColor=white"></a>
<a href="https://www.salesforce.com/trailblazer/dhickox1"><img src="https://img.shields.io/badge/Salesforce_Certified-00A1E0.svg?style=for-the-badge&logo=Salesforce&logoColor=white"></a>
<a href="https://drive.google.com/file/d/1CP9By-ne-0wNJV5oPaMWgpZTmYzfDXlg/view?usp=sharing"><img src="https://img.shields.io/badge/HubSpot_2024-FF7A59.svg?style=for-the-badge&logo=HubSpot&logoColor=white"></a>
<a href="https://drive.google.com/file/d/1PW6IOubCGghuNoB-nUXobNl1ErvxVR7m/view"><img src="https://img.shields.io/badge/Google_Certified-4285F4.svg?style=for-the-badge&logo=Google&logoColor=white"></a>
<a href="https://www.youtube.com/channel/UCeHPkw1Uk9QhMTu35Yf1FBQ/featured"><img src="https://img.shields.io/badge/YouTube-FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white"></a>
<img src="https://komarev.com/ghpvc/?username=frozzel&label=PROFILE+VIEWS&style=for-the-badge&color=7033FD">
</p>

---

### 🤖 Arwin: AI Voice Assistant &nbsp;<sub>Cyrus Group Innovations · live</sub>

https://github.com/user-attachments/assets/067c7f58-6555-4831-8132-580e1ad426ee

Visitors talk to Arwin and it answers out loud through a 3D avatar with lip-sync. Answers come from Cyrus Group's own knowledge base through a RAG pipeline I built in-house (OpenAI embeddings, MongoDB vector storage, cosine-similarity search). It remembers the conversation, picks up lead details as they come up, sends finished leads to HubSpot with an AI-written summary, and runs an MCP server so other AI agents can use HubSpot too.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![OpenAI](https://img.shields.io/badge/GPT--6_Luna-412991?style=flat-square&logo=openai&logoColor=white) ![Azure](https://img.shields.io/badge/Azure_Speech_+_Avatar-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-Embeddings_+_Vector_Search-412991?style=flat-square&logo=openai&logoColor=white) ![HubSpot](https://img.shields.io/badge/HubSpot-FF7A59?style=flat-square&logo=hubspot&logoColor=white) ![MCP](https://img.shields.io/badge/MCP_Server-111111?style=flat-square)

[![Server](https://img.shields.io/badge/Server_repo-181717?style=for-the-badge&logo=github)](https://github.com/frozzel/CYRUS-SERVER) [![Client](https://img.shields.io/badge/Client_repo-181717?style=for-the-badge&logo=github)](https://github.com/frozzel/Demo_VR_Site) [![Demo](https://img.shields.io/badge/Try_it_live-2DD4BF?style=for-the-badge&logo=googlechrome&logoColor=black)](https://cyrusgroupinnovations.com)

---

### 🍽️ Harbor Street Tavern: AI Takeout Ordering &nbsp;<sub>live demo</sub>

https://github.com/user-attachments/assets/f3c7b312-773f-4bdf-be9d-fb7d8bee9f7e



Arwin as a restaurant host: talk or type your order and she builds the ticket in real time. GPT-6 Luna changes the order only through tool calls that are checked against the menu in code, so the AI can't invent items or prices. Paid add-ons and upsells are charged correctly (all money math in cents), allergy answers come only from menu data, she reads the order back, and phone and email are typed instead of spoken. Confirmed orders go straight into a **Square POS sandbox**: Square prices the cart after every change and the ticket shows "✓ Square agrees" when its total matches mine, then the order is created with a pickup time and paid with a test card, while a live console shows each Square API call. Built on 30 years in restaurants.

📞 **She answers the phone, too.** Arwin takes orders over a real phone line through Twilio ConversationRelay, with the same menu, cart rules and Square sandbox. Callers can interrupt her, she reads the order and total back, and nothing is placed without a yes. Tested with real calls. [How it works](https://github.com/frozzel/CYRUS-SERVER#phone-line-apiphone)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![OpenAI](https://img.shields.io/badge/GPT--6_Luna_Tool_Calling-412991?style=flat-square&logo=openai&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Azure](https://img.shields.io/badge/Azure_Speech-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Square](https://img.shields.io/badge/Square_POS_(sandbox)-3E4348?style=flat-square&logo=square&logoColor=white) ![Twilio](https://img.shields.io/badge/Twilio_ConversationRelay-F22F46?style=flat-square&logo=twilio&logoColor=white)

[![Demo](https://img.shields.io/badge/Order_from_Arwin-2DD4BF?style=for-the-badge&logo=googlechrome&logoColor=black)](https://cyrusgroupinnovations.com/demo) [![Server](https://img.shields.io/badge/Server_repo-181717?style=for-the-badge&logo=github)](https://github.com/frozzel/CYRUS-SERVER) [![Client](https://img.shields.io/badge/Client_repo-181717?style=for-the-badge&logo=github)](https://github.com/frozzel/Demo_VR_Site)

---

<a href="https://github.com/frozzel/uni-server"><img src="https://github.com/frozzel/frozzel/blob/63a9fc8f1afe7447e8074be5e67a79bfa6c3c591/Black%20Playful%20Animated%20Welcome%20Channel%20Youtube%20Intro%20Video.gif" width="100%"></a>

### ⚡ AI Content Automation Server &nbsp;<sup>`v3.2.1`</sup>

A content team that never sleeps: GPT writes the posts, DALL·E 3 makes the images, and the server publishes to LinkedIn, Facebook, Instagram, X and HubSpot on schedule. The hard part was the plumbing: OAuth flows, token refresh, and rate limits across five platforms.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![OpenAI](https://img.shields.io/badge/GPT_+_DALL·E_3-412991?style=flat-square&logo=openai&logoColor=white) ![Meta](https://img.shields.io/badge/Meta_API-0467DF?style=flat-square&logo=meta&logoColor=white) ![LinkedIn](https://img.shields.io/badge/LinkedIn_API-0A66C2?style=flat-square&logo=linkedin&logoColor=white) ![X](https://img.shields.io/badge/X_API-000000?style=flat-square&logo=x&logoColor=white)

[![Repo](https://img.shields.io/badge/View_repo-181717?style=for-the-badge&logo=github)](https://github.com/frozzel/uni-server)

---

### 🐍 Python AI Lab

<table>
<tr>
<td width="50%" valign="top">

**📄 [PDF Chatbot with RAG](https://github.com/frozzel/Data-Summarization-Using-RAG-and-LangChain)**<br>
Upload a PDF, ask it questions. Answers come from retrieved chunks of your document.<br>
<sub>Python · Flask · LangChain</sub>

</td>
<td width="50%" valign="top">

**🎙️ [Meeting Transcriber](https://github.com/frozzel/Business-AI-Meeting-Companion-STT)**<br>
Upload a meeting recording, get a transcript. LLM summaries are next on the roadmap.<br>
<sub>Python · Whisper · Transformers · Gradio</sub>

</td>
</tr>
<tr>
<td valign="top">

**🐟 [Babel Fish Voice Assistant](https://github.com/frozzel/Babel-Fish-with-LLM-STT-TTS)**<br>
Talk to an AI and hear it answer: speech-to-text → LLM → text-to-speech.<br>
<sub>Python · Flask · watsonx · Watson Speech</sub>

</td>
<td valign="top">

**📊 [Machine-Learning Notebooks](https://github.com/frozzel/Multi-class-Classification)**<br>
Logistic regression (one-vs-all, one-vs-one), decision trees and linear regression on real datasets.<br>
<sub>Python · scikit-learn · pandas · Matplotlib</sub>

</td>
</tr>
</table>

---

### 📬 mail-drafts-mcp: Safe AI Email Triage

A security-minded MCP server that lets Claude triage Apple Mail, save reply drafts and check what was actually sent (read-only, allowlisted accounts only), with no send, delete or move code by design. Email text reaches AppleScript only as arguments, never as script source, so a malicious email can't inject commands. About 400 lines, and it needs only macOS Automation permission.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![MCP](https://img.shields.io/badge/MCP_Server-111111?style=flat-square) ![AppleScript](https://img.shields.io/badge/AppleScript-000000?style=flat-square&logo=apple&logoColor=white)

[![Repo](https://img.shields.io/badge/View_repo-181717?style=for-the-badge&logo=github)](https://github.com/frozzel/mail-drafts-mcp)

---

<a href="https://sea-turtle-app-z2bd9.ondigitalocean.app/"><img src="https://github.com/frozzel/meta-verse/blob/0a16c33bd2490f004673c2da8a6aa4db97c5e864/src/assets/images/Meta-Verse.gif" width="100%"></a>

### 🥽 Meta-Verse: VR + ChatGPT

Walk around a 3D world in your browser and talk to an AI character with your voice.
<sub>A-Frame · ChatGPT · Web Speech API</sub> &nbsp; [![Repo](https://img.shields.io/badge/View_repo-181717?style=flat-square&logo=github)](https://github.com/frozzel/meta-verse)

---

### 💼 Client work

<table>
<tr>
<td width="33%" align="center"><a href="https://cozythrowie.com"><img src="https://github.com/frozzel/cozythrowie/raw/f3c4dbc91a5344158e7921b3cb44ab04966654b6/src/images/new/SpringPic%20copy.png" width="100%"></a><br><b>Cozy Throwie</b><br><sub>AI blogging platform · MERN · GPT · DALL·E 3</sub></td>
<td width="33%" align="center"><a href="https://dollar4scholar.com"><img src="https://github.com/frozzel/dollar4scholar-client/blob/4cbaa00f9a5b4302c6f56005e6e9e612ccc5a00f/src/assets/img/screenshots/sc-0.png?raw=true" width="100%"></a><br><b>Dollar4Scholar</b><br><sub>Stripe · Cloudinary · Brevo</sub></td>
<td width="33%" align="center"><a href="https://wheelhousestudios.org"><img src="https://github.com/frozzel/wheelhousestudios/blob/fe180da8cdb694a044e93f2f792a9b79289466fc/src/images/Screenshot1.png?raw=true" width="100%"></a><br><b>Wheel House Studios</b><br><sub>React · HoneyBook</sub></td>
</tr>
</table>

---

### 🛠 Toolbox

<p align="center">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="42" alt="Python">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="42" alt="JavaScript">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="42" alt="Node.js">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="42" alt="React">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" height="42" alt="MongoDB">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="42" alt="PostgreSQL">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" height="42" alt="pandas">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/scikitlearn/scikitlearn-original.svg" height="42" alt="scikit-learn">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" height="42" alt="Tailwind">&nbsp;
<img src="https://skillicons.dev/icons?i=aws" height="42" alt="AWS">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/digitalocean/digitalocean-original.svg" height="42" alt="DigitalOcean">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/salesforce/salesforce-original.svg" height="42" alt="Salesforce">&nbsp;
<img src="https://www.vectorlogo.zone/logos/hubspot/hubspot-icon.svg" height="42" alt="HubSpot">&nbsp;
<img src="https://www.vectorlogo.zone/logos/stripe/stripe-ar21.svg" height="42" alt="Stripe">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="42" alt="Git">&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="42" alt="Linux">
</p>
<p align="center"><sub>Plus: OpenAI API · LangChain · RAG &amp; embeddings · function calling · Flask · Express · Three.js · REST APIs · OAuth · LinkedIn / Meta / X APIs</sub></p>
