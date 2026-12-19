![Amandeep Singh · Full-stack web developer in Kolkata, India](./assets/kolkata.svg)

[**Portfolio**](https://amandeep-singh-portfolio7.vercel.app/) &nbsp; · &nbsp; [**LinkedIn**](https://www.linkedin.com/in/amandeep-singh-17304b320) &nbsp; · &nbsp; [**Email me**](mailto:amandeepsingh48525@gmail.com)

I build web apps with **React, Node.js, Express and MongoDB**. I graduated in 2026 with a B.Tech in Information Technology. I’m available immediately for junior developer roles and internships in India.

## Selected projects

<table>
  <tr>
    <td width="34%"><a href="./assets/chat.jpg"><img src="./assets/chat.jpg" alt="ChatOrbit sample conversation in the General room" width="300" /></a></td>
    <td>
      <strong>ChatOrbit</strong> · Real-time group chat<br /><br />
      Try switching rooms in the guest demo. Signed-in users chat live through Socket.IO and see the latest 50 messages from MongoDB.<br /><br />
      <a href="https://orbit-chat-project.vercel.app/demo"><strong>Try the demo</strong></a> · <a href="https://github.com/Amandeep0008/chatorbit">Code</a> · <a href="https://github.com/Amandeep0008/chatorbit/blob/main/client/test/conversation.test.js">Tests</a>
    </td>
  </tr>
  <tr>
    <td width="34%"><a href="./assets/tracker.jpg"><img src="./assets/tracker.jpg" alt="Local tracker demo filtered to two sample applications in the Applied stage" width="300" /></a></td>
    <td>
      <strong>Job Application Tracker</strong> · MERN dashboard<br /><br />
      Track applications across six stages with totals for each user. The live app requires sign-in. The local demo shown here uses sample data.<br /><br />
      <a href="https://job-application-tracker-frontend-uu66.onrender.com/"><strong>Open app</strong></a> · <a href="https://github.com/Amandeep0008/job-application-tracker">Code</a> · <a href="https://github.com/Amandeep0008/job-application-tracker/blob/main/backend/test/jobs.test.js">API tests</a> · <a href="https://github.com/Amandeep0008/job-application-tracker/blob/main/frontend/test/pipeline.test.js">Filter tests</a>
    </td>
  </tr>
  <tr>
    <td width="34%"><a href="./assets/cinebook.jpg"><img src="./assets/cinebook.jpg" alt="CineBook seat map showing three selected seats with a total price of ₹650" width="300" /></a></td>
    <td>
      <strong>CineBook</strong> · Movie ticket booking<br /><br />
      Select A1, C1 and E1 for a ₹650 total. Start the demo checkout and open a second tab to see the five-minute seat hold. No payment is taken.<br /><br />
      <a href="https://cinebook-booking-engine.vercel.app/"><strong>Try the demo</strong></a> · <a href="https://github.com/Amandeep0008/cinebook-booking-engine">Code</a> · <a href="https://github.com/Amandeep0008/cinebook-booking-engine/blob/main/booking.test.js">Tests</a>
    </td>
  </tr>
</table>

## A bug I fixed

In ChatOrbit, a slow request could load the wrong room’s messages. Checking the room name alone missed a case where I left General and came back before the first request finished.

I gave each room visit a unique ID. To test the fix, I delayed the first query and switched from General to JavaScript and back. Only the final visit returned a message history.

[See the change](https://github.com/Amandeep0008/chatorbit/pull/1) · [Read the server code](https://github.com/Amandeep0008/chatorbit/blob/main/server/index.js)

## Tools I use

- **Frontend** · JavaScript, React, HTML, CSS, Vite
- **Backend** · Node.js, Express, Socket.IO, MongoDB, Mongoose
- **Testing and deployment** · Node.js test runner, Postman, Git, Vercel, Render
