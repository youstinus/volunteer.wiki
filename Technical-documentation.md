### Intro


### Back-end

#### Technologies used

#### Tests

#### APIs

##### Organizations

##### Pictures

##### Projects

##### Reviews

##### Users

##### Volunteers




### Front-end
This site was built using [GitHub Pageses]()
#### Technologies used

#### Pages

##### About page
"About us" page contains minimal functionality. 
- It uses ```FormGroup, FormBuilder, Validator``` libraries in order to compute with user formed data for sending an email:
  - User must enter a valid email and some type of message, which then will be checked by formBuilder validators.
  - If data has passed the requirements leaveComment() method calls sendEmail() method. This method then with the information filled by the user sends an email to our volunteering.platypus@gmail.com. This function uses ```HttpClient, HttpHeaders``` libraries. It calls post function to send an email to us.
- It uses ```StreamingMedia, StreamingVideoOptions``` form '@ionic-native/streaming-media/ngx' to start presentation video, which is called form startVideo() method. This method uses a new instance of streamingVideoOptions and calls playVideo method. It then loads video from [site](https://drive.google.com/uc?authuser=0&id=1m1CcQUV15qzUJpdmG48rgsTMb-UKUjmN&export=download)
- It also uses ```NavController, MenuController, ToastController, AlertController, LoadingController``` libraries. They used navigation in pages, on open specific sources in different browser tabs and also about visual information for the user if his actions are done correctly. 
##### Calendar page

##### Change password page

##### Footer

##### Header

##### Login page

##### Main page

##### Menu

##### Create project page

##### Organization page

##### Organizations list page

##### Organizations settings page

##### Privacy policy page

##### Project page

##### Project edit page

##### Projects list page

##### Registration page

##### Volunteers list page

##### Volunteers settings page

