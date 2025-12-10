# Number Of The Task We Did

We did number 1: _"We discussed that foundation models typically only generate artifacts (e.g., text, graphics) based on the software product. Enhance your project to take action on behalf of the user based on the output of your ML component. For example, if your product allows users to write reviews of courses they have taken, perhaps you may use your ML component to generate a good title for the review based on the review contents. Then, set the title based on this result, which should then be reflected in your database."_

# Description of ML Component

This enhanced component helps users because once a location is selected, it is a section where it suggests the user things to do in that location. Also, we enhanced our previous component because we have it respond to filters, so to prevent it from over calling API we set a cool down with debounce. It calls the function only if the last time we called it was over 2 seconds ago. This new component helps users because it shows them a location according to their saved filters and things to do in that specific city to help the user decide if the location is a good fit for them or not.
**Disclaimer**: There is a rate limit of 5 so don't spam the AI calls, but you will need to select a location for the new component to work.

New Things To Do In Location Logic: https://github.com/CSCI-40500-Fall-2025/project-10/commit/0b9674ee7b6bc7985bea8968dcbac82e576b9c44#diff-0ff739d2e286ed5e04df42275c6db1c4b41510ef29b40c1124fb0c2f29d84b5dR20-R28

# How Enhancement Differs

This differs because this time, we have the component suggest things to do in the city after this information is given by the user. We also have a cool down to disallow spamming use our API on small filter changes, and now together we have a location suggested based on filters and things to do in that city to check for fit with the user.

Debounce Logic (Buffer for 2 seconds) - https://github.com/CSCI-40500-Fall-2025/project-10/commit/0b9674ee7b6bc7985bea8968dcbac82e576b9c44#diff-0ff739d2e286ed5e04df42275c6db1c4b41510ef29b40c1124fb0c2f29d84b5dR43

# How We Integrated The Component

The component was similar, same MUI component and we made a new endpoint for this. We call the Gemini API and feed it the location from the response body to the system prompt, and the component suggests locations in the city in bullet form. A challenge was definitely being rate limited and running out of credits and creating new keys. At any point if it breaks, please reach out and we can use another key. Attached is an image of how it looks for city Austin.
<img width="1284" height="605" alt="Screenshot 2025-12-08 at 9 30 50 PM" src="https://github.com/user-attachments/assets/b3deb65a-5a41-41f6-b877-c90c5c094154" />



