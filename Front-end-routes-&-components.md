This is the front-end routes and components for mobile User-Agents. Non-mobile User-Agents will have a different UI.

Routes are described as:      
`/path`

Components are described as:   
* `component_name`   
* * `nested_component_name`

Components will only have their subcomponents described once. When referenced later the subcomponents should be assumed from the previous definition.   
 
## Public routes

`/login`   
* page content

`/signup`   
* page content

## Auth routes & their components

### `/` The users feed
* `mobile-header`  
* `post_feed` 
* * `post`
* * * `post-header`   
* * * * `followable-icon` 
* * * `post-image`   
* * * `post-buttons`   
* * * * `post button`   
* * * `likes-lable`   
* * * `post-body`
* * * `post-comments`
* * * * `comment`
* `bottom-nav`   

### `/post` A particular post  
* `mobile-header`  
* `post`   
* `bottom-nav`

### `/post/comments` The comments on a post
* `mobile-header` 
* `comment-input`
* `comment`
* * `followable-icon`
* * `comment-body`
* `bottom-nav`

### `/profile/:id` A users profile page   
* `mobile-header` 
* `followable-icon`
* `profile_details`
* * `profile_summary`
* * `post_grid`
* * `posts_feed`
* `bottom-nav`

### `/profile/:id/followers` A users followers   
* `mobile-header` 
* `followable_items`
* * `followable_item`
* * * `followable-icon`
* `bottom-nav`

### `/profile/:id/following` A users following   
* `mobile-header` 
* `followable_items`
* `bottom-nav`

### `/explore` Search profiles and hashtags    
* `mobile-header` 
* * `followable_items`
* * * `followable_item`
* `bottom-nav`

### `/create/style` Image editor   
* `mobile-header` 
* `image_editor`
* * `?`
* `bottom-nav`

### `/create/details` Post editor   
* `mobile-header` 
* `post_caption_editor`
* * `followable-icon`
* `bottom-nav`


### `/activity` The notification feed
* `mobile-header` 
* `activity_items`
* * `activity_item`
* * * `followable-icon`
* `bottom-nav`

### `/account` The loged in users account page   
* `mobile-header` 
* `followable-icon`
* `profile_details`
* `bottom-nav`
 
### `/account/options` The account options page  
* `mobile-header` 
* page content
* `bottom-nav`
 
### `/account/edit` Change the users details   
* `mobile-header` 
* page content
* `bottom-nav`

### `/account/password` Change the users password
* `mobile-header`
* page content 
* `bottom-nav`

[Back](https://github.com/leesavage09/notinstagram/wiki)