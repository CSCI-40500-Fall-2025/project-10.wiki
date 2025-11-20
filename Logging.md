# Description of Logging Strategy:

We had different granularities of logs, warn, error, info, fatal, and fine logs. We wanted to use the warn logs to warn users of particular errors that could ruin the experience for them, so for example invalid field enters in our login/signup pages. Error logs were for try catch blocks and any time the program caught an error we would log it. Info logs meshed making it more visible about what route we are on and if certain things like parsing the request body were successful and also if the actual response was successful. Fatal logs were for things like some key errors, if something could cause corrupt data in our database, and if there was privacy issues so a hashed password that was in reality not properly hashed.

# Our Logger Description

We chose to use **Pino** because it is well compatible with Node.js environments and we are building a web app utilizing node. It is a super flexible logging framework with different granularities of logging that we needed for this assignment. It includes all the necessities like formatting options, customizable log levels, and more. What's more is that it is easily compatible with Express.js which is our backend framework, so having backend logs was super seamless and made Pino an easy choice. It is also compatible with Vercel where we have deployed.

# Our Logging Console

Our choice of logging console was Vercel monitoring. This is where we have deployed our backend, and is very well compatible with Pino. Basically under our backend deployment if we click in, there is a section for logs at the top. This is where all of our logs appear for the appropriate user actions, and can be easily monitored there.

# Recent CI Run

https://github.com/CSCI-40500-Fall-2025/project-10/actions/runs/19522929504/job/55889844101

This CI under "Verify Build Ouput Exists" shows that our backend actually exists and the server runs, giving us a fine sign of our server being able to sustain itself when deployed.

# Four Permalinks

**Fine Permalink** for /admin/init route: https://github.com/CSCI-40500-Fall-2025/project-10/blob/c66b7c449fabc269e3fce5b68bdfa1a7f7d4b116/server/src/index.ts#L33

**Error Permalink** for if a user is not found: https://github.com/CSCI-40500-Fall-2025/project-10/blob/c66b7c449fabc269e3fce5b68bdfa1a7f7d4b116/server/src/index.ts#L168

**Warn Permalink** for if user is trying wrong password: https://github.com/CSCI-40500-Fall-2025/project-10/blob/c66b7c449fabc269e3fce5b68bdfa1a7f7d4b116/server/src/index.ts#L238

**Fatal Permalink** for if hash is not existing and could cause privacy issues: https://github.com/CSCI-40500-Fall-2025/project-10/blob/c66b7c449fabc269e3fce5b68bdfa1a7f7d4b116/server/src/index.ts#L194

**Info Log** for if the request body is non parsable meaning the user might need to switch something up: https://github.com/CSCI-40500-Fall-2025/project-10/blob/c66b7c449fabc269e3fce5b68bdfa1a7f7d4b116/server/src/index.ts#L221


# URL Of Logging Console

https://vercel.com/taf0711s-projects/project-10/logs

# Example of What You Should See

<img width="1400" height="700" alt="Screenshot 2025-11-19 at 9 57 08 PM" src="https://github.com/user-attachments/assets/7d47813b-fe8f-4472-a23d-eaf3599728ce" />




