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