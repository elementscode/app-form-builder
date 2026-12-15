![Form Builder: The signed-in owner's forms, each with its status, its number of questions, its number of responses and the time of the latest response.](.github/form-builder.png)

# Form Builder

An open source form builder for small teams that collect registrations, applications and feedback, with a drag-to-reorder editor, public forms with file uploads, a responses page with summary charts and CSV export. Use the form builder as it is, or ask an AI agent such as Claude Code for each change your team needs.

**[Run the form builder on your machine](https://elements.dev/apps/form-builder)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Question editor.** Add short text, long text, email, number, single choice, multiple choice, date, rating and file upload questions. Drag a question to a new position in the form.
- **Public forms.** Each form has a public link that anyone can open and fill in without an account. The owner can stop accepting responses from the builder.
- **File uploads.** A form can ask for a file of up to 5 MB, such as a résumé. The owner opens the uploaded file from the responses page.
- **Summary charts.** The responses page shows a bar chart for each choice and rating question, and the latest answers to each text question.
- **Responses table.** Every response is a row in a table, one column per question. The owner can delete a response and export all of them as CSV.
- **Owner emails.** The form's owner gets an email for each new response. A checkbox in the form's settings turns these emails off.

## Elements

You continue building the form builder with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This form builder is built with these parts of Elements:

- **Live tables.** Forms, questions and responses update on the builder and the responses page as the owner edits and as visitors submit.
- **Sign-in and sessions.** Owner accounts, so each person sees and edits only their own forms and responses.
- **File uploads.** The public form accepts a file for each file question and stores the file with the response.
- **RPC functions.** The public form calls a server function that checks each answer and saves the response.
- **Jobs.** A background job sends the owner's email for each new response.
- **Email.** The new response email lists the answers and links to the responses page.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
