# States

### User state:
* Contains the following:
  * Id, firstName, lastName, email, username, password, profile_pic_url, created_at, updated_at

### Followers state: 
 * Contains the following:
  * Id, user_id, blog_id, created_at, updated_at

### Likes State:
* Contains the following:
  * Id, user_id, post_id, is_liked, created_at, updated_at

### Post Images: 
* Contains the following:
  * Id, post_id, image_url, created_at, updated_at

### Blogs: 
* Contains the following:
  * Id, owner_id, default_blog, blog_title, banner_img_url, blog_avatar_url, blog_name, description, created_at, updated_at

### Posts:
* Contains the following:
  * Id, blog_id, user_id, post_title, post_type, post_description, video_embed_code, image_embed_code, likes, reblogs, comments, notes, created_at, updated_at

### Comments
* Contains the following:
  * Id, post_id, user_id, comment, created_at, updated_at