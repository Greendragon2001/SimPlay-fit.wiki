# Simplay Fit API Overview
Simplay fit's API is written using python's flask library, which allows for a simplified setup of GET and POST endpoints. There is a total of 8 endpoints at the current moment: get_settings, update_settings, get_stats, update_stats, get_workout_list, save_workout_list, generate_workout, login.

Unity's UnityWebRequest operates asynchronously with IEnumerator, so you typically use coroutines to handle API calls without blocking the main thread

to grab auth tokens:
![image](https://github.com/user-attachments/assets/8cb3db9b-25f8-47af-a056-6345a7c19628)

## response classes:
### response:
![image](https://github.com/user-attachments/assets/6eb0be8a-8a7a-442d-8731-08166b1ae40a)


## get_settings
Receives the user Authtoken, and accesses the related document in the settings DB, if a user is found, returns an object of the settings class. Settings class is comprised of Sound, interface, controls, and graphics.

## update settings
Receives an instance of the settings class and a user authtoken, and accesses the related document in the settings DB. If the user document is found, it updates the values held by the object, and returns code 200.

## get_stats
Receives the user Authtoken, and accesses the related document in the stats DB. if a user is found, returns an object of the stats class. Stats class is comprised of calories burned, favorite workout, time spent working out, number of workouts. 

## update_stats
Receives an instance of the stats class and a user authtoken, and accesses the related document in the stats DB. If the user document is found, it updates the values held by the object, and returns code 200.

## get_workout_list:
Receives the user Authtoken, and accesses the related document in the saved_workouts DB. if a user is found, returns an object of the workoutlist class. Workoutlist class is comprised of an array of workout objects, each workout object is comprised of 5 workouts.
![image](https://github.com/user-attachments/assets/9271ea7e-631f-4789-842f-7bdabbdf956f)


## save_workout_list
Receives an instance of the workoutlist class and a user authtoken, and accesses the related document in the saved_workouts DB. If the user document is found, it updates the values held by the object, and returns code 200.
![image](https://github.com/user-attachments/assets/9b091cdb-3a03-403a-9b9d-92c08aba34b1)


## login
Receives a user authtoken, and accesses the related document in the users DB, and the settings DB. If the user document is found, it will return the username, and an instance of the setting class.
![image](https://github.com/user-attachments/assets/5b9d905d-8343-440b-82a6-9daa67004d46)


## Workout Generation - generate_workout
workout generation operates a different to the other endpoints, where the others either access preexisting data from the DB, or are given data from the user, this endpoint uses previous data to create new data. The program uses SKlearn(subset of pandas library) to generate a decision tree, and a Bayes algorithm through an AI model. However, at current the Model is producing far too many false positives, since we have not properly trained the models yet. 
