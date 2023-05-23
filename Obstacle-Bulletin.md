## What are some expected hurdles for this project? How should we approach them?

* Should there be restrictions in the default blog?
  * We should have it so that we can't change the blog name. Everything else, banner, avatar, title, and description should be able to be changed.

* When traveling to different pages, like the user following or user likes, do we want the user radar and the "Check out these blogs" tab to be present? If so, should we just have a default template with both of those things included?

* What will be under feed when a new account is created? 

* Do we want post filters?(Mature, ect)

* Do post include tags? If so will there be a tab to filter by tags?

* Is our blog/ user posts route going to include the blog name or Id? For instance, api/blogs/:id or api/blogs/SterlingsBlog ?

* Is user settings going to include delete user?

* Will users be able to make posts privately?

* Do we want to include the "palette" tab under users drop-down that has many themes? Or do we want light and dark mode, or no choice at all?

* Will we include query filters?

* If the user see's their own post in feed, will it include an edit and delete button? 

* Any time we edit or delete a post, blog, user setting changes, do we want a "Are you sure you want to apply these settings?" popup?

* Will user settings page include the ability to set a birthday and changing email?

* What will be the character limit on blog names, blog titles, post titles, post bodies, and tags?

* Will our edit blog page have a side bar for posts, following, blog settings? If so, we could use this component in the user drop down as well.

* When hovering over a user profile picture next to a post, do we want a preview post up of their blog?

* When looking at a users post and traveling to notes, do we an oldest vs newest post filter?\

* Should users be able to edit/ delete their comments?

* Should videos on the feed automatically play when scrolled over? 

* Future additions: 
  * Separate drop downs per blog
  * Chat
  
* Path:
  * clone Skelton -> configuration Skelton -> build cambam boards -> build first route -> models ->  build tables and foreign keys -> make routes that included database queries


