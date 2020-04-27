The inital build is for mobile User-Agents. Non mobile useragets will eventulay receve a diffrent UI

Routes are described as    
`/path`

Components are described as 
* `component_name`   
* * `nested_component_name`

Components will only have their subcomponents described once. When referenced later the subcomponents should be assumed from the previous definition 
 
## Public routes

`/login`   
`/signup`

## Auth routes & their components

### `/` The users feed
* `mobile-header`  
* `posts` 
* * `post`
* * * `post-header`   
* * * * `profile-icon`   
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
* * `profile-icon`
* * `comment-body`
* `bottom-nav`

### `/profile/:id` A users profile page   
* `mobile-header` 
* `profile-icon`

* `bottom-nav`

### `/profile/:id/followers` A users followers   
* `mobile-header` 
* 
* `bottom-nav`

### `/profile/:id/following` A users following   
* `mobile-header` 
* 
* `bottom-nav`

### `/explore` Search profiles and hashtags    
* 
* `bottom-nav`

### `/create/style` Image editor   
* 

### `/create/details` Post editor   
* 

### `/activity` The notification feed
* `mobile-header` 
* 
* `bottom-nav`

### `/account` The loged in users account page   
* `mobile-header` 
* 
* `bottom-nav`
 
### `/account/options` The account options page  
* `mobile-header` 
* 
* `bottom-nav`
 
### `/account/edit` Change the users details   
* `mobile-header` 
* 
* `bottom-nav`

### `/account/password` Change the users password
* `mobile-header` 
* 
* `bottom-nav`

[Back](https://github.com/leesavage09/notinstagram/wiki)