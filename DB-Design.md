# Collections

## Accounts 
- handled by meteor, just add a reference of the user id when creating 'owned' objects

## Log
This is the workout log structure for user

## Exercises
This holds all the known exercises

Exercise document:
```json
{
  "createdBy" : "user",
  "name" : "exerciseName",
  "type" : "time/set"
}
```

## Routines
This holds groups of user defined workout routines

```json
{
  "createdBy" : "user",
  "name" : "routineName",
  "description" : "description",
  "exercises" : 
  [
    {
      "repetitions": "1",
      "sets": "1",
      "exerciseid" : "id"
    },
    {
      "repetitions": "5",
      "sets": "1",
      "exerciseid" : "id"
    }
  ]
}
```

## Schedules
This holds user defined schedules for their workouts