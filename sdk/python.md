# sdk/python.md

For Django, Flask and FastAPI.

1. Keep the secret key in settings loaded from the environment.
2. One helper function sends the POST to the verify endpoint with a 5-second timeout
   and returns true only when `success` is true and `hostname` is expected.
3. Django: call it in the form's clean method and raise a validation error on false.
   Flask: call it at the top of the view. FastAPI: make it a dependency of the route.
