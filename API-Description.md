##Overview
Welcome to the API documentation! This API is designed to [briefly describe the purpose of the API, e.g., handle user authentication, manage data, etc.]. It provides a variety of endpoints to interact with the system and integrate with your application.

For a detailed view of the API endpoints, please refer to the Swagger documentation, available here: [Plumpy Swagger](https://area-1.onrender.com/api-docs)

To obtains more informations like the differents service, action and triggers available on Plumpy, please take a look to: [About.json](https://area-1.onrender.com/about.json)

---

## Plum Workflow and Cron Jobs

Our system operates using **Plums**, which are composed of **actions** and **triggers**. When a Plum is created and added to the database, our backend system automatically creates a **Cron job**.

### What is a Cron Job?

A **Cron job** is a scheduled task that runs periodically at fixed intervals. In our case, the cron job is set to check for specific conditions associated with the trigger every minute. It constantly monitors the status and evaluates whether the conditions for the trigger are met.

### How it Works

1. **Plum Creation**: When a Plum is created and stored in the database, our backend system generates a Cron job associated with the trigger linked to that Plum.
   
2. **Trigger Evaluation**: The Cron job runs at regular intervals (every minute). It checks if the conditions of the trigger are satisfied.

3. **Trigger Activation**: When the conditions for the trigger are fulfilled, the Cron job returns a `true` value, signaling the backend to proceed with executing the corresponding function or action associated with the Plum.

4. **Plum Deletion or Modification**: If a Plum is created, modified, or deleted, the backend adjusts the corresponding Cron job. If the Plum is deleted, the Cron job is removed; if it's modified, the Cron job is updated accordingly to reflect the changes.

This automated process ensures that actions are executed only when their associated triggers are activated, providing an efficient and scalable way to manage scheduled tasks in our system.

---

### Run the backend

If you want to run the backend you need to clone this repository.
You need to have node install on your computer: [Node.js](https://nodejs.org/en/download).

```bash
git clone git@github.com:FppEpitech/AREA.git
```

Move into the backend folder, install all dependencies and run it.
```bash
cd express-backend
npm i
npx ts-node index.ts
```
