Quick summary of API provided by cleansweep.

## Authorization Tokens

Cleansweep currently supports HTTP Basic Auth. 

Generate an authorization token by visiting `/accounts/tokens` and use that token as password for HTTP Basic Auth.

## API Endpoints

### /api/user

Provides information about the logged in user.

    $ curl -u someone@example.com http://<host>/api/user
    Enter host password for user 'someone@example.com':
    {
      "created": "2015-10-09T03:19:27.470384",
      "email": "someone@example.com",
      "id": 1,
      "name": "Some One",
      "phone": "9876500000",
      "place": {
        "key": "KA/AC158/PB0203",
        "name": "PB0203 - Adarsha Vidya Mandira, Room No-1",
        "place_type": "PB"
      },
      "voterid": null
    }

### Add Volunteer

End Point: `/api/<place-key>/volunteers/add`

    $ curl -u someone@example.com:secretauthtoken \
        -X POST -H 'Content-Type: application/json' \
        -d '{"name": "Lal Gore", "email": "lalgore@example.com", "phone": "9876500010"}' \
        http://<host>/api/KA/AC158/PB0203/volunteers/add

The above one will add `"Lal Gore"` as a new volunteer to `KA/AC158/PB0203`.

On success, the response will look like the following:

    {
        "status": "ok",
        "message": "Added new volunteer successfully",
        "volunteer": {
            "name": "Lal Gore", 
            "email": "lalgore@example.com",
            "phone": "9876500010"
        }
    }

On error:

    {
        "status": "failed", 
        "errors": [...]
    }