## Table of contents
* [Daily meetings](#daily-meetings)
* [Sprint planning](#sprint-planning)
* [Sprint backlog and estimation](#sprint-backlog-and-estimation)
* [New data model](#data-model)
* [Barber Shop fake data](#barber-shop-fake-data)
## Daily meetings
### Nov 13, 2017
Sprint 1 has finished, and we have fixed a little tweaks in design. With that general design of application is finished.
We are discussing about data model, and we have new concept in data model that will improve performance of database, also we are talking about which technologies to use, and how to implement it. 

### Nov 14, 2017
Decision was made to use database system and firebase in combination.

### Nov 15, 2017  
Before we start anything we have to define the data models. We made sprint backlog as seen in the picture, also we made a new project on GitHub [Barber Shop Fake Data](https://github.com/master-eng-inf/BarberShopFakeData). In this project we are going to put all the fake data in JSON format.
![Sprint backlog](https://i.imgur.com/Z854TNw.jpg)

### Nov 20, 2017
We used this daily meeting to choose tasks from sprint backlog that each individual will do.   

### Nov 21, 2017
Starting the issues, we realized that we need to change Data Model in order to improve de appointment functionaly.
We discussed posibles changes in the Data Model.

### Nov 22, 2017
We decided the changes that we will apply in the Data Model (appointment functionality).

## Sprint planning
The focus of this sprint will be set onto the database and firebase setup. We have decided to use firebase and database symultaneously, firebase will be used for login functionalities such as login with google account etc. And PostgreSQL for 
database.

## Sprint backlog and estimation
| Sprint backlog task | Estimation |
| :--- | :---: |
| `Improve barber shop prices pre appointment activity design` | 2 |
| `Improve barber shop free hours activity design` | 2 |
| `BarberShop free hours activity's recycle view changing cards background color on scroll` | 3 |
| `Define application models` | 5 |
| `Barber completion of the schedule list, using JSON fake data receivement (barber)` | 4 |
| `Barber promotion list, using JSON fake data receivement (barber)` | 5 |
| `Barber services List, using JSON fake data receivement (barber)` | 5 |
| `Barber fake services creation, without database connection (barber)` |  |
| `Barber fake promotion creation, without database connection (barber)` |  |
| `(Fake data) Get barber shop list` |  |
| `(Fake data) Get promotional promotions` |  |
| `(Fake data) Barber Promotion Detail` | 3 |
| `(Fake data) Get barber shop free hours` | 6 |
| `(Fake data) Get Barber shop general information` |  |
| `Firebase connection (parked)` |  |
| `Login` |  |
| `(Fake data) Get user next appointments list` |  |
| `(Fake data) Barber Promotion Detail` | 3 |
| `(Fake data) Barber Service Detail` | 3 |
| `New implementation of Service and Promotion Classes` | 5 |

## Barber shop fake data
[Barber shop fake data(JSON)](https://github.com/master-eng-inf/BarberShopFakeData)
Following link takes us to a new repository where we stored fake data in JSON . 

## Data model
New concept in data model.
  
![Data Model](https://i.imgur.com/lPjZ1QN.png)

