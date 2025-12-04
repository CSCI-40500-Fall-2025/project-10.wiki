# Description

Our project's learning component recommends the best apartment for a young individual that is moving out of their current home. It uses the existing apartment data and suggests the best one based on space and cost.

# How We Integrated The Component

On the listings page, we first made a block component right under the filters section. Then, we have a clear message on this component that reads "Generating recommendation" that makes it clear to the user that this will find the best apartment for them. Finally, it spits out the best apartment based on the factors mentioned above. We used Google's GenAI for our AI component. On the backend we prompted it to spit out the best listing and on the front end called this route and displayed this recommendation response in our box component.

# Challenges Faced

We were trying to figure out how to not call the api too much so we called on backend. Also rather than responding to filters it does it on initial load because prompting it based on filters challenged us.

# Self Assessment

It performs well. On initial load, it recommends the apartment that has good space for good pricing which is what we intended.

# Enhancements

It should definitely respond to filters in the future, where users can adjust filters on what they are looking for and the component can react based on these filters and not a system prompt that renders on initial load and asks for the best apartment just in terms of space and cost country wide. This should only respond after the filters are fixed and the user is done with putting in their desired parameters for search.
