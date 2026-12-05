<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=190&section=header&text=Amandeep%20Singh&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=MERN%20Stack%20Developer&descAlignY=58&descSize=20" alt="Amandeep Singh banner" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=14B8A6&center=true&vCenter=true&width=520&lines=Building+full-stack+apps+with+MERN;Real-time+apps+with+Socket.io;Open+to+junior+%26+intern+roles+across+India" alt="Typing animation" />

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0F766E?style=for-the-badge&logo=vercel&logoColor=white)](https://amandeep-singh-portfolio7.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amandeep-singh-17304b320)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:amandeepsingh48525@gmail.com)

</div>

## 👋 About me

B.Tech IT graduate (2026) from Kolkata, India. I build full-stack web apps with React, Node.js, Express and MongoDB, and I'm looking for a junior or intern developer role.

- 🔭 Building: real-time and full-stack projects
- 📚 Learning: data structures and algorithms, backend fundamentals
- 📍 Open to jobs in any city in India

---

## 🚀 Projects

### 💬 ChatOrbit: real-time chat app
[**Live demo**](https://orbit-chat-project.vercel.app/) · [**Source code**](https://github.com/Amandeep0008/chatorbit)

![ChatOrbit chat screen](https://raw.githubusercontent.com/Amandeep0008/chatorbit/main/docs/screenshots/chat.png)

A chat app where users sign up, join chat groups and talk live. Messages are saved, so the history is still there when you come back.

**Features**
- Register and log in with JWT authentication, with passwords hashed using bcrypt
- Three chat groups (General, JavaScript, Random), each with its own separate conversation
- Messages delivered instantly to everyone in the group using WebSockets (Socket.io)
- The last 50 saved messages load when you join a group
- Live online users list and an animated "typing" indicator
- Responsive layout with avatars, message grouping and timestamps

**How it works**
The React app logs in through the REST API and receives a token. It then opens a Socket.io connection and sends the token in the handshake, and the server checks it before allowing the connection. Joining a group puts the user in a Socket.io room. Each message is saved in MongoDB and then broadcast to that room.

**Tech:** `React` `Vite` `Node.js` `Express` `Socket.io` `MongoDB` `Mongoose` `JWT` `bcrypt`
**Deployed on:** Vercel (frontend) and Render (backend)

**What I learned:** how WebSockets differ from REST, how to keep conversations separate with rooms, how to protect a socket connection with JWT, and how to debug a production-only bug where file names are case-sensitive on Linux but not on Windows.

---

### 📋 Job Application Tracker: full-stack MERN app
[**Live demo**](https://job-application-tracker-frontend-uu66.onrender.com/) · [**Source code**](https://github.com/Amandeep0008/job-application-tracker)

A tracker to keep all job applications in one place and see how the search is going.

**Features**
- Add, edit and delete job applications
- Six pipeline stages (Wishlist, Applied, Assessment, Interviewing, Offered, Rejected) changed from a dropdown, with colored status badges
- A stats dashboard showing the number of applications in each stage
- Register and log in, with each user seeing only their own data

**How it works**
The Express API follows an MVC structure (routes, controllers and Mongoose models) with schema validation. Authentication uses JWT with bcrypt hashing, and a protect middleware guards every private route. The stats dashboard is powered by a MongoDB aggregation pipeline (`$match`, `$group`) that runs per user. The React frontend talks to the API through an Axios service layer.

**Tech:** `React` `Vite` `Node.js` `Express` `MongoDB` `Mongoose` `JWT` `bcrypt` `Axios`
**Deployed on:** Render, with environment-based configuration

**What I learned:** structuring a backend in layers, securing routes with middleware, and using aggregation to compute data in the database instead of in the browser.

---

### 🎬 CineBook: movie ticket booking app
[**Live demo**](https://cinebook-booking-engine.vercel.app/) · [**Source code**](https://github.com/Amandeep0008/cinebook-booking-engine)

A booking app where users browse movies, pick seats and check out.

**Features**
- Interactive seat map with premium, standard and economy tiers and dynamic pricing
- Simulated checkout with card number, expiry date and CVV validation and automatic formatting
- A rule-based chatbot (CineBot) that answers keywords, with timed delays to feel like a real API
- Bookings and seat availability saved in the browser, so they survive a page reload

**How it works**
Seat state is tracked in a 2D array, and booked seats update the pricing and the display. Bookings are stored in localStorage and restored when the page loads.

**Tech:** `HTML5` `CSS3` `JavaScript` `localStorage`
**Deployed on:** Vercel

**What I learned:** managing state in plain JavaScript without a framework, validating user input, and keeping the interface in sync with saved data.

---

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,react,nodejs,express,mongodb,html,css,java,git,github,vscode,postman&perline=12" alt="Skills" />
</p>

## 🐍 Contribution snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Amandeep0008/Amandeep0008/output/github-snake-dark.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/Amandeep0008/Amandeep0008/output/github-snake.svg" />
  </picture>
</p>

## 📫 Contact

amandeepsingh48525@gmail.com · [LinkedIn](https://www.linkedin.com/in/amandeep-singh-17304b320) · [Portfolio](https://amandeep-singh-portfolio7.vercel.app/)
