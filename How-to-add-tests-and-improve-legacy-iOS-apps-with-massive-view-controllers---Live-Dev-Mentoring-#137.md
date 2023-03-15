https://github.com/amirtutunchi/SampleProjectModularity

what caio does steps?
1- try to build app is working
2- are there any tests? can we run the tests? does it run fast? doest it run uitest or unit test ? so deactivate uitest? commit and have a clean state


- if legacy code working fine don't touch it until you need to add a change. if adding a new feature then add tests to add tests so you have confidence that you don't break anything else the tests will not pass 


here we need to add a new design for the filter and refactor filter view controller and make sure nothing breaks

# what to test?
### add the most simplest test first
<img width="818" alt="Screenshot 2023-03-04 at 3 59 23 AM" src="https://user-images.githubusercontent.com/28492677/222850236-97ac1316-9e3b-414c-9500-708e418df554.png">
* init
* view did load
 * default / initial ui values 
  * with filter initialzer and without
* does it fire any network request?( can come inside view did load tests)
 * on success?
 * on failure?
* filter changed?
 * was the UI updated?
 * does it fire any network requests?
  * on success?
  * on failure?


1- can we initialize or create the view controller?
>  load the vc from the storyboard
<img width="330" alt="Screenshot 2023-03-04 at 4 01 04 AM" src="https://user-images.githubusercontent.com/28492677/222850689-15044d3c-594e-4ed7-bb6c-e8d3d8dc66fe.png">

2-what is the initial ui values?
<img width="341" alt="Screenshot 2023-03-04 at 4 10 45 AM" src="https://user-images.githubusercontent.com/28492677/222852473-f2b18fa4-1ee2-4445-9840-b10b4d3775d9.png">

- we want our tests to be always deterministic either pass or fail but with nw request we don't get that behaviour so we need a way to prevent nw request from happening. 
can be any request be it db or file system any request that can go wrong

-so inital table view value is not 0 cause nw request bringds data immediately hence the test fails so we 

- we have no control over the singleton so we want someway to pass depency and control it somehow and intercept it inside our tests so easiest way is to do below
<img width="1094" alt="Screenshot 2023-03-04 at 4 27 47 AM" src="https://user-images.githubusercontent.com/28492677/222854134-924da1b4-c51a-4737-a012-b60ed1c83dba.png">

<img width="791" alt="Screenshot 2023-03-04 at 4 45 25 PM" src="https://user-images.githubusercontent.com/28492677/222898414-abbd3d4c-e155-4c51-8c3f-0661881d7e47.png">

<img width="770" alt="Screenshot 2023-03-04 at 4 49 07 PM" src="https://user-images.githubusercontent.com/28492677/222898575-80027b35-2ffd-4cfe-9d37-fff0750f24d6.png">
<img width="790" alt="Screenshot 2023-03-04 at 10 45 37 PM" src="https://user-images.githubusercontent.com/28492677/222920919-d2a3413a-f71b-4e3b-a0c1-43b9b1029678.png">

- if there are dependencies needed to test view controller just extract them like above and don't test it through the viewcontroller but have a separate test for it 

3- test tableview through view did load
<img width="775" alt="Screenshot 2023-03-04 at 10 52 42 PM" src="https://user-images.githubusercontent.com/28492677/222921222-9f3b45df-f797-4f72-8406-ddaab5f81e22.png">

- we can only be confident if we get a failing test
- make factory for tests to make it easier 

- we should not just test the count we should also test if the values are rendeered on the ui
<img width="803" alt="Screenshot 2023-03-04 at 10 57 06 PM" src="https://user-images.githubusercontent.com/28492677/222921418-629e3955-03f6-4a60-b4bf-7c7ee8fc6869.png">

<img width="845" alt="Screenshot 2023-03-05 at 1 17 42 AM" src="https://user-images.githubusercontent.com/28492677/222926912-687aa5ed-2766-4db7-aba1-ba48b4371505.png">
- keep internal properties private that are not needed outside the class to prevent it from being exposed to clients and you can test it through public APIs or methods like tapping a button
- you dont need to test private properties directly you can test the behaviour by calling the public apis and testing the outcome

- if a client is using the property just for reading we can also private set it 

- view controller shouldn't do filtereing another component should be dong the filtering that can reused with a different ui lets say swiftui
so for this initially we write initial intgeration tests for view controller for a safety net and when then we test drive a another component that does filtering and then compose it with view controller where 


steps
1- there was no service so the only way to tests was through the ui so we added tests for the view controller including the filreting which even though wasn't ideal but gave us a safety net incase anything fails
2- then we wrote a service with its own tests and replaced the filtering in the view controller with the service but we still didnt remove the filtering tests from the view controller cause we didn't know at that point that we didn't break anything so once we tested that the view controller and we know the filtering tests were working fine with the service integerated we went on and removed those tests from view controller as the tests were repetitive filtering tests which we were testing through the view controller and the service had those tests.
3- very important to test in integeration first to keep the same behaviour before replacing with a new component and wriitng its test cause you may break something as you're not checking in integeration like here viewcontroller integeration with whatever service
very important in legacy codebase to preserve behaviour at all costs



- until you're confident with your code you keep the integeration tests there


##  process of testing any legacy code
-
*** first add tests
*** don't change behaviour or refactor! make sure tests work fine by comminting out production code. the tests should fail on if production is commented out.when you're confident that this partucular code is testing what we want to refactor then do below

*** extract the code to the new class , still keep test in integeration and test the new class in isolation


***
then compose the new class together and make sure integeration tests pass and since now we're confident everything is working fine and correctly we can remove the integeration tests . 


* most important point is don't refacotr if we don't have the tests


# refactoring a view controller with 20 dependencies will take time 
- try to test one thing at a time the one you need to change right now like here refacotring the filer so only test this part and then refacotr it out. for filter you might only need 2-3 dependecnies so focus only on these extract them and make them easy to repalce during tests. so you're done with the filer 
- next time move on to something else in the vc which might use 2-3 dependecies try to deal with them in isolation and not deal with all 20 dependices on one go
- better approach is to refactor little by little the part of the code that needs to be changed so it will take time but you're always delviering and being productiive cause when you refactor you're making sure the behaviour is the same so its not adding some value to the business but its adding value to develoopers so you're doing both at the same time if you take both things together

# questions

* question1
<img width="1191" alt="Screenshot 2023-03-12 at 4 28 01 PM" src="https://user-images.githubusercontent.com/28492677/224541599-a54cb784-114c-4605-a1fd-85890155edca.png">

- follow test driven development first 
first change the test you'll see the tests failing cause we still haven't changed the ui then you change the UI to make the tests pass so this way you're not fighting against the tests and you're behaviour is covered

* question2 why inject the closure and not the instance of the class
<img width="1334" alt="Screenshot 2023-03-12 at 6 37 43 PM" src="https://user-images.githubusercontent.com/28492677/224548299-d4a3095d-b7c0-49fc-9e3b-a135535170e8.png">
<img width="844" alt="Screenshot 2023-03-12 at 6 38 06 PM" src="https://user-images.githubusercontent.com/28492677/224548318-7552ff9f-2bda-4e1a-a0b8-b3743c3e1785.png">

- much simpler, don't care about other methods and complexities , only care about one,nw client may have many methods and no need to mock here
- closure also acts as a boundary and doesn't couple with whoever implemennts it so it can be in any module
- also closure can come from any where it can be nwclient or db or anything of that sort its just a protocol 