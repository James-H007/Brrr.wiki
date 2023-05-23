## What are some expected hurdles for this project? How should we approach them?

* Should there be restrictions in the default blog?
  * We should have it so that we can't change the blog name. Everything else, including the banner, avatar, title, and description should be able to be changed.

* When traveling to different pages, like the user following or user likes, do we want the user radar and the "Check out these blogs" tab to be present? If so, should we just have a default template with both of those things included?
  * For now, let's just have the feed just show the navigation bar, the posting options, and then the posts the users follow.

* What will be under the feed when a new account is created?
  * Two possibilities:
    * Recommended random blogs to follow
    * Show a button that redirects to the "Explore" page for users to follow.

* Do we want post filters? (Mature, etc)
    * No, let's not put any filters.

* Do posts include tags? If so will there be a tab to filter by tags?
    * No, let's not include the tag system for now.

* Is our blog/ user posts route going to include the blog name or Id? For instance, api/blogs/:id or api/blogs/SterlingsBlog ?
    * We fetch the blog id from the backend API of /blogs/:id, but then have the link display as /blogs/SterlingsBlog

* Will users be able to make posts privately?
    * No, users cannot make posts privately

* Do we want to include the "palette" tab under the users drop-down that has many themes? Or do we want light and dark mode, or no choice at all?
    * Let's just go for a light and dark mode.

* Will we include query filters?
    * I'm not exactly sure what this question means, but we will have queries in general.

* If the user sees their own post in the feed, will it include an edit and delete button?
    * Yes, it will show a pencil icon and a trashcan icon to represent those. 

* Any time we edit or delete a post, blog, or user setting changes, do we want a "Are you sure you want to apply these settings?" popup?
    * Yes.

* Will the user settings page include setting a birthday and changing email?
    * No.

* What will be the character limit on blog names, blog titles, post titles, post bodies, and tags?
    * Limit for Blog Names: 30 characters
    * Limit for Blog Titles: 50 characters
    * Limit for Post Titles: 50 characters
    * Limit for post bodies: 10,000 characters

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


