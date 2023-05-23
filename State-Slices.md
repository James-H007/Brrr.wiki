# States

### User state:
* Contains the following:
  * Id, firstName, lastName, email, username, password, profile_pic_url, created_at, updated_at

### Blogs state: 
* Contains the following:
  * Id, owner_id, default_blog, blog_title, banner_img_url, blog_avatar_url, blog_name, description, created_at, updated_at

### Posts state:
* Contains the following:
  * Id, blog_id, user_id, post_title, post_type, post_description, video_embed_code, image_embed_code, likes, reblogs, comments, notes, created_at, updated_at

### Post Images state: 
* Contains the following:
  * Id, post_id, image_url, created_at, updated_at

### Likes State:
* Contains the following:
  * Id, user_id, post_id, is_liked, created_at, updated_at

### Comments state:
* Contains the following:
  * Id, post_id, user_id, comment, created_at, updated_at

### Followers state: 
* Contains the following:
  * Id, user_id, blog_id, created_at, updated_at

```
{
 state: {
  Users: {
    [user_id]: {
      id: user_id,
      firstName: '',
      lastName: '',
      profile_pic_url: '',
      email: '',
      password: '',
      created_at: '',
    },
  },
  Blogs: {
    [blogId]: {
      id: blogId,
      owner_id: user_id,
      default_blog: false,
      blog_title: '',
      banner_img_url: '',
      blog_avatar_url: '',
      blog_name: ''.
      description: '',
      created_at: '',
      updated_at: '',
    },
  },
  Posts: {
    [postId]: {
      id: postId,
      blog: blog_id
      owner: user_id
      post_title: '',
      post_type: ''.
      post_description: '',
      video_embed_code: '',
      image_embed_code: '',
      likes: '',
      reblogs: '',
      comments: '',
      notes: '',
      created_at: '',
      updated_at: '',
    },
  },
  post_images: {
    [imageId]: {
      id: imageId,
      post: post_id,
      image_url: '',
      created_at: '',
      updated_at: '',
    },
  },
  Likes: {
    [likeId]: {
      id: likeId,
      liker: user_id,
      post: post_id,
      is_liked: true,
      created_at: '',
      updated_at: '',
    },
  },
  Comments: {
    [commentId]: {
      id: commentId,
      post: post_id,
      comment_poster: user_id,
      comment: '',
      created_at: '',
      updated_at: '',
    },
  },
  Followers: {
    [follower_id]: {
      id: follower_id,
      following: user_id,
      blog: blog_id,
      created_at: '',
      updated_at: '',
    },
  },
} 
}
```
