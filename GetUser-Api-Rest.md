# Get User

Returns json data about a single user.

* **URL **

    /rest/user

* **Method**:
POST

* **Data Params**

  -JSON : 

    {"login":"userEmail","password":"userPassword"}
  -XML :

    <user>
        <login>userEmail</login>
        <password>userPassword</password>
    </user>

* **Success Response**:

Code: 200 

    Content: {"name": "userName",
      "password": "userPassword",
      "nif": "userNif",
      "email": "userEmail",
      "pollingStationCode": "userPollingStationCode"
    }

* **Error Response**:
Code: 404 NOT FOUND 
  
    Content:
    {
      "timestamp": x,
      "status": 404,
      "error": "Not Found",
      "exception": "es.uniovi.asw.voteraccess.service.exception.VoterNotFoundException",
      "message": "No such voter",
      "path": "/rest/user"
   }
* **Sample Call**:

    public VoterDTO find(VoterDTO voter) {
        try {
            RestTemplate restTemplate = new RestTemplate();
            String uri ="url.../rest/user";
            voter = restTemplate.postForObject(uri, voter, VoterDTO.class);
        } catch (HttpClientErrorException e) {
            throw new VoterNotFoundException();
        }
        return voter;
    }