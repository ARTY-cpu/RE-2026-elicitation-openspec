# Requirements elicitation

## What this exercise is about

You will practise requirements elicitation. You will interview **Elena**, the head of the registrar's office of a regional museum, who wants a system to manage the loans of artworks to other museums. You will then write the requirements of that system as OpenSpec specifications.

In the 2nd interview, you will have the chance to ask follow-up or new questions, improve your understanding of the system, and improve the software specification.

## Before you start

- Prepare an interview script. In the 1st interview, it should be based on context-free questions, but remember that you can depart from the script when appropriate.
- Install OpenSpec on your computer.
- Do not look up information about museum loan procedures on the Internet. The museum, its rules and its people are fictional, and Elena is the only source for this exercise.

## How session 1 works

Session 1 takes place on **Tuesday 15th, from 16:00 to 20:00**. The website is only available during that time.

1. Open the link that is published in [this Moodle activity](https://moodle.upm.es/titulaciones/oficiales/mod/url/view.php?id=560184). The address starts with `http://`, not `https://`; your browser may warn that the page is "not secure". Please do not share the link outside the course.

2. The first page is called **Interview with a simulated client**. It has two tabs:

   - **Start** (the first time): type **your name** and **choose a PIN**, then press **Continue**.

   - **I already have a session** (when you come back, for example, after a failure): type your **session ID** and your **PIN**, then press **Sign in**.

3. After **Continue** the page shows your **session ID** (for example `K7M-42QX`) in a large box. **Write down the ID and your PIN now** (a screenshot is fine). You will need them to:

   - come back to your conversation or export it,
   - start interview 2 in session 2, and
   - fill in the pull request template.

   Tick **I have written them down** and press **Start the interview**.

4. You arrive at the interview screen. Elena has already greeted you.

5. Interview Elena as long as you wish. You do not need to close the interview.

   - Talk to Elena as you would to a client, in everyday business language. She is not a software person: she will not understand modelling or technical terms, and she will not answer questions such as "draw me a class diagram".

   - Elena answers briefly and may say she has to check something. Ask again in other words, or ask about something else.

   - Use good interviewing practices, e.g., establish rapport, make summaries, ask for clarifications, etc.

6. Elena is a Llama 3.2 3B model. It is a small model due to limited laboratory resources, and the consequence is that it can make mistakes.

   - For that reason, you will have an AI assistant on the right side of the screen. It may comment on what Elena says. A comment appears in that panel as a yellow card labelled *Warning*. It is one or two short sentences that point out something Elena said that seems doubtful or inconsistent.

   - Sometimes answers may be slower than usual, and the assistant may stop working for a while. Please be patient. The models receive many requests simultaneously.

7. When you finish, export the conversation (button **Export conversation (.md)**). Read it whenever you need to remember what Elena said while you write the specification (do not paste it into `/opsx:propose`, see below). The platform will shut down after the session, so you will not be able to access the website later. The conversation is not **lost**; if you forget to download the conversation, ask the instructor, who will download it for you.

## After session 1

1. Fork the repo <https://github.com/GRISE-UPM/RE-2026-elicitation-openspec>. Clone it and work in that folder. Later, you will send a pull request to the original repo, which the professor will use to review the specification and provide feedback.

2. Use the `/opsx:propose` command of OpenSpec to create a delta, and **commit**. The text that follows `/opsx:propose` should not be the exported chat or a piece of it, because it will confuse the model; split the problem into suitable pieces: capabilities and actions.

3. Modify the `proposal.md` and `spec.md` files. As the exercise is greenfield (there are no previous specifications or code), the agent will infer the capabilities. Choose the capabilities you prefer. **Commit** again when you finish editing.

   - In session 1 every requirement is new, so write all of them as `ADDED` requirements. Do not use `MODIFIED` unless you really want to modify something.

   - `/opsx:apply` may change the `proposal.md` and `spec.md` files. The commit mentioned above is a measure for the instructor to know exactly your edits before `/opsx:apply`.

4. We do not need to progress into implementation, but if you are curious, type `/opsx:apply`. In that case, you will need to adjust `design.md` and `tasks.md`. Do not commit any code: only the `openspec/` folder goes into the repository.

5. Use the `/opsx:archive` to integrate the delta and **commit**. Again, this commit is a preventive measure so that your local model does not rewrite the `archive` folder.

6. Go to (2) as many times as needed.

7. Push and send a pull request to the original repository. Fill in the pull request template (your session ID, and the coding agent and model you used), because this information is necessary to identify your work.

Please complete these steps by Thursday 17th, so that the details do not fade from your mind.

## The feedback for session 1

The instructor will provide two pieces of feedback before Friday 18th:

  - To what degree your interview has been effective in eliciting domain information.

  - To what degree your interview has followed good interviewing practices.

## How session 2 works

Session 2 takes place on **Friday 18th, from 15:00 to 19:00**. It is exactly the same as session 1, except for the way you enter:

1. Open the link and choose the tab **I already have a session**.
2. Type the **session ID and the PIN you wrote down in session 1** (do not choose **Start**: it would create a new session and your two interviews would not be linked), and press **Sign in**.
3. Press **Start interview 2**. Elena does not remember interview 1. If you want to read or continue interview 1, press **Continue interview 1** instead.

Export interview 2 with the **Export conversation (.md)** button, as in session 1: it is a different file from the one of interview 1.

## After session 2

Do the same as in session 1, with the exception that you do not need to fork and clone again. Now you can also use `MODIFIED` (and `REMOVED`) requirements to change what you wrote in session 1. You should create the deltas in your existing fork, and add the commits to the existing pull request. You do not need to fill in the template again: the session ID is the same.

Please complete and push the project by Tuesday 22nd. If you want to make further changes and improvements, you are welcome to make them until Monday 28th.

## The feedback for session 2

The same as in session 1, plus a review of the OpenSpec project specification.

## More sessions?

Interested students may want a 3rd interview to improve their interviewing skills and gather further information about the problem domain: please tell the instructor if you do it. It is completely voluntary.