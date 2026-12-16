<a name="readme-top"></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=7BAFD4&text=Cardio&fontColor=13294B&fontSize=48&fontAlignY=32&desc=AI%20flashcards%20from%20your%20course%20materials&descAlignY=55&section=header" alt="Cardio: AI flashcards from your course materials" width="100%">

[![Gabrielle's LinkedIn][g-linkedin-shield]][gabrielle-linkedin-url]

**Nobody wants to spend study night typing flashcards.** Cardio makes them from your lecture slides and reading PDFs, then keeps bringing back the ones you miss.

Our team of four built it as a new feature on an existing course website, for Foundations of Software Engineering (COMP 423) at UNC Chapel Hill in Spring 2026.

### Built With

[![Python][Python]][Python-url]
[![TypeScript][TypeScript]][TypeScript-url]
[![Angular][Angular]][Angular-url]
[![FastAPI][FastAPI]][FastAPI-url]
[![PostgreSQL][PostgreSQL]][PostgreSQL-url]
[![OpenAI][OpenAI]][OpenAI-url]
[![Docker][Docker]][Docker-url]
[![GitHub Actions][GitHubActions]][GitHubActions-url]

### Demo video

<a href="https://www.youtube.com/watch?v=qAdg9gOFjnE">
  <img src="https://img.youtube.com/vi/qAdg9gOFjnE/hqdefault.jpg" alt="Watch the Cardio demo on YouTube" width="480">
</a>

## What it does

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="screenshots/03-upload.png" alt="Upload screen with set name and optional prompt" width="100%"><br>
      <b>Upload.</b> Drag and drop a PDF or PowerPoint, name the deck, and optionally add a prompt such as "focus on definitions." Progress updates live, and a failure shows a clear message.
    </td>
    <td width="33%" valign="top">
      <img src="screenshots/05-study-session.png" alt="Study session with correct and missed buttons" width="100%"><br>
      <b>Study session.</b> Progress ("Card 5 of 20"), correct and missed buttons with undo, and a running score for the session.
    </td>
    <td width="33%" valign="top">
      <img src="screenshots/06-practice-mode.png" alt="Practice mode on cards that need mastering" width="100%"><br>
      <b>Practice mode.</b> Brings back only the cards you have missed more often than you have gotten right. Each right answer erases an earlier miss, so the list shows what you struggle with now.
    </td>
  </tr>
</table>

## My part of Cardio

**Tracking and studying.** I pushed to add performance tracking and planned it in short build cycles called sprints. After reworking how answers are saved so quick clicks all count, I built the study screens, practice mode and a live score.

**Card generation.** To make cards more consistent, I rewrote the AI's instructions: one fact per card, with answers taken from your file. Cardio now reads over four times more of a document.

**Polish and teamwork.** I added drag-and-drop upload, reviewed teammates' code and helped fix their setups. Error messages no longer expose private details.

**A choice we made:** each card keeps a simple tally of right and missed answers. Practice mode needs nothing more to choose which cards to bring back, so we didn't store a history of every session.

## How I used AI: it drove, I navigated

In pair programming, the driver writes the code while the navigator reviews it and watches the bigger picture. With AI, my job was navigator. Our course set the bar: give the tool focused context, review its work hard and own what you keep.

- **Gave it context.** GitHub Copilot and Claude Code worked from our sprint requirements and wrote code, including parts of the upload step that keeps your decks private. Claude helped review the design and draft prompts.
- **Reviewed as a team.** After tests and type checks, changes went into pull requests (proposed updates), where teammates could catch issues and share what they thought.
- **Caught what tests missed.** Flashcard decks shouldn't belong to a class, but code from Copilot filed each upload under one anyway. All the tests passed. A review with Claude caught the mistake and we fixed it, so now I check what code does, not just whether it passes.
- **Chose the model.** Timing logs showed a deck took about 60 seconds on one model and about 5 on another. Making the faster one the default cut the wait from a minute to seconds.

## How it works

An Angular front end talks to a FastAPI back end with a PostgreSQL database. When you upload a file, a background job pulls out the text and asks an OpenAI model (GPT-4o mini, via Azure) for flashcards. Automated checks require tests to cover all of the back-end code.

## Results and what's next

**Results.** We deployed it and demoed it to classmates and instructors after each of two sprints. Their feedback asked for performance tracking, support for full lecture slideshows and reading of text inside slide images. Reading more of each document was our answer to the slideshow request.

**Limits and next steps.** Card accuracy was never formally scored, so check cards against your notes. Long files are only partly read, a new deck has at most 10 cards, text inside images is skipped and files are capped at 10 MB. Those are the next things to fix.

The live app is offline because it ran on a class API key, so the video is the best way to see it. Source code is not public because this is a course and team project.

## Team

Built with [Kennedy Cameron](https://github.com/Kennedy12202), [Aniqa Ali](https://github.com/aniqaali), and [Shruti Patel](https://github.com/p-shruti).

## Acknowledgments

Thank you to [Kris Jordan](https://github.com/KrisJordan), who teaches COMP 423, for the course and the website Cardio was built on.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[g-linkedin-shield]: https://img.shields.io/badge/linkedin-gabrielle-white?style=for-the-badge&logo=linkedin&labelColor=%230A66C2
[gabrielle-linkedin-url]: https://linkedin.com/in/gabrielleestewart
[Angular]: https://img.shields.io/badge/angular-%23DD0031?style=for-the-badge&logo=angular&logoColor=white
[Angular-url]: https://angular.dev
[TypeScript]: https://img.shields.io/badge/typescript-%233178C6?style=for-the-badge&logo=typescript&logoColor=white
[TypeScript-url]: https://www.typescriptlang.org
[FastAPI]: https://img.shields.io/badge/fastapi-%23009688?style=for-the-badge&logo=fastapi&logoColor=white
[FastAPI-url]: https://fastapi.tiangolo.com
[Python]: https://img.shields.io/badge/python-%233776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org
[PostgreSQL]: https://img.shields.io/badge/postgresql-%23336791?style=for-the-badge&logo=postgresql&logoColor=white
[PostgreSQL-url]: https://www.postgresql.org
[OpenAI]: https://img.shields.io/badge/openai-%23412991?style=for-the-badge&logo=openai&logoColor=white
[OpenAI-url]: https://openai.com
[Docker]: https://img.shields.io/badge/docker-%232496ED?style=for-the-badge&logo=docker&logoColor=white
[Docker-url]: https://www.docker.com
[GitHubActions]: https://img.shields.io/badge/github%20actions-%232088FF?style=for-the-badge&logo=githubactions&logoColor=white
[GitHubActions-url]: https://github.com/features/actions
