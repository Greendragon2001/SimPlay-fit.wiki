# Simplay Fit API Overview
Simplay fit's API is written using python's flask library, which allows for a simplified setup of GET and POST endpoints. There is a total of 8 endpoints at the current moment: get_settings, update_settings, get_stats, update_stats, get_workout_list, save_workout_list, generate_workout, login.

Unity's UnityWebRequest operates asynchronously with IEnumerator, so you typically use coroutines to handle API calls without blocking the main thread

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

## save_workout_list
Receives an instance of the workoutlist class and a user authtoken, and accesses the related document in the saved_workouts DB. If the user document is found, it updates the values held by the object, and returns code 200.

## login
Receives a user authtoken, and accesses the related document in the users DB, and the settings DB. If the user document is found, it will return the username, and an instance of the setting class.

`using System.Collections;`
`using UnityEngine;`
`using UnityEngine.Networking;`

`public class APIlogin : MonoBehaviour`
`{`
    `private string baseURL = "http://your-server-ip:your-port";`
    `private string authToken = "test"; // Replace with actual token`

    `void Start()`
    `{`
        `StartCoroutine(Login());`
    `}`

    `IEnumerator Login()`
    `{`
        `string url = baseURL + "/login";`
        `string jsonData = "{\"Token\": \"" + authToken + "\"}";`

        `UnityWebRequest request = new UnityWebRequest(url, "GET");`
        `byte[] bodyRaw = System.Text.Encoding.UTF8.GetBytes(jsonData);`
        `request.uploadHandler = new UploadHandlerRaw(bodyRaw);`
        `request.downloadHandler = new DownloadHandlerBuffer();`
        `request.SetRequestHeader("Content-Type", "application/json");`

        `yield return request.SendWebRequest();`

        `if (request.result == UnityWebRequest.Result.Success)`
        `{`
            `Debug.Log("Login Success: " + request.downloadHandler.text);`
        `}`
        `else`
        `{`
            `Debug.LogError("Login Failed: " + request.error);`
        `}`
    `}`
`}`


## Workout Generation - generate_workout
workout generation operates a different to the other endpoints, where the others either access preexisting data from the DB, or are given data from the user, this endpoint uses previous data to create new data. The program uses SKlearn(subset of pandas library) to generate a decision tree, and a Bayes algorithm through an AI model. However, at current the Model is producing far too many false positives, since we have not properly trained the models yet. 
