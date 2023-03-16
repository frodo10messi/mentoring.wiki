https://github.com/iamluisg/UniversityViewer
<img width="1395" alt="Screenshot 2023-03-16 at 12 42 38 AM" src="https://user-images.githubusercontent.com/28492677/225424828-763ebef1-ddeb-49b2-b4ba-89c58a070d03.png">

there are two ways 
1. mock dependenty by conforming to protocol and creating some sort of polymorphic interface
<img width="763" alt="Screenshot 2023-03-16 at 12 43 39 AM" src="https://user-images.githubusercontent.com/28492677/225425025-ff531164-9d86-4482-876b-6ef0ef7dc97e.png">

2.have a stand alone view with a model and then have a container view which would have the view model and the stand alone view and then you could preview the stand alone view easily as it is just a data and doesn't need any dependency 
<img width="593" alt="Screenshot 2023-03-16 at 12 44 46 AM" src="https://user-images.githubusercontent.com/28492677/225425287-ef0ac278-ece7-4429-a26b-7a68d2a1cf3d.png">
<img width="588" alt="Screenshot 2023-03-16 at 12 45 28 AM" src="https://user-images.githubusercontent.com/28492677/225425436-1a9fed0c-b127-430a-88db-02e5d4d3d6ae.png">

<img width="770" alt="Screenshot 2023-03-16 at 3 38 54 AM" src="https://user-images.githubusercontent.com/28492677/225459124-42f7d155-f7e2-4b92-9a16-5872361eb1ba.png">
* have an observed object and some one else inject the decencies for you . use  observed object if view model has many dependencies and have it injected in the view
<img width="702" alt="Screenshot 2023-03-16 at 3 42 19 AM" src="https://user-images.githubusercontent.com/28492677/225459630-5efbe435-4c24-403b-8c21-a391ce734652.png">

<img width="851" alt="Screenshot 2023-03-16 at 3 50 23 AM" src="https://user-images.githubusercontent.com/28492677/225460708-780a666c-ada1-4d6f-80b4-ef59ee1b6720.png">
- another method apart from closure is to have a published property inside view model which will be set when at-gesture is called and anyone listening to the published property on the view model will get the new value
<img width="857" alt="Screenshot 2023-03-16 at 3 54 21 AM" src="https://user-images.githubusercontent.com/28492677/225461212-42ea2ac5-c06c-4ed9-abc6-45cdbf3fb25d.png">
<img width="709" alt="Screenshot 2023-03-16 at 3 56 24 AM" src="https://user-images.githubusercontent.com/28492677/225461491-c957dc5e-fbea-470d-9390-3ce53d4cd9f7.png">


<img width="932" alt="Screenshot 2023-03-16 at 3 57 10 AM" src="https://user-images.githubusercontent.com/28492677/225461578-05a33e13-12d7-40da-8b1c-8e857d81afd0.png">
* so currently the search bar is in uikit and list is in swiftui so there is a container view controller that is sued to show both views
search bar event is delegated to the container and onwards to the list in swiftui! this looks good
 
can we have another approach? no its fine

![Uploading Screenshot 2023-03-16 at 4.19.13 AM.png…]()
- depends on requirement, make diagram and see what is coupled with what and add in adapters or have different models for modules etc see the program for more details

<img width="1197" alt="Screenshot 2023-03-16 at 4 27 12 AM" src="https://user-images.githubusercontent.com/28492677/225466065-46e8d2ed-2d0c-413d-a6ba-3b43d08baba0.png">
- swiftui view only needs name and country but we are giving it the whole model so have an adapter layer that does the conversion instead of passing the whole model

<img width="1058" alt="Screenshot 2023-03-16 at 4 29 32 AM" src="https://user-images.githubusercontent.com/28492677/225466338-fe6aa4e9-984c-488d-be2e-61dced3d8b74.png">

<img width="661" alt="Screenshot 2023-03-16 at 4 37 50 AM" src="https://user-images.githubusercontent.com/28492677/225467270-7fb9e815-3944-4c0e-92eb-d283e3dd91c4.png">
* when testing combine publishers Caio likes to capture all the events that happen and assert the state changes . 
subscribe to the test state before firing any event assert after firing changes
<img width="735" alt="Screenshot 2023-03-16 at 5 22 13 AM" src="https://user-images.githubusercontent.com/28492677/225477101-3de53395-36d1-473e-9112-83717a2a9de8.png">

