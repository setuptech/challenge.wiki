
# SETUP TECH Mobile Developer Technical Challenge

### Business Requirement
As an user I want to be able to see a list of my mails, including mail attachment photo, title and date. I also want to be able to see the mail details on the details screen and full description when I click on the mails list item.

### API Specification
### Get list of Mails

* Protocol `HTTP`
* Hostname `assessment.dev01.squaredbyte.com`
* Method `GET`
* Endpoint `/api/public-letter-list`
*  Query String Parameters
    - offset

      * Description: Starting index.
      * Data type: Integer.
    - limit

      *  Description: Number of items requested
      *  Data type: Integer.

 * Response example: HTTP code 200

          [
             {
            "id": 4,
            "title": "Title 1",
            "subject": "Subject of Title One",
            "destino": "Albufeira",
            "photo": [
                "http://assessment.dev01.squaredbyte.com/upload/5bffc01643fde.png"
            ],
            "document_number": 2,
            "deadline": "2018-11-28 16:27:00",
            "status": "Pending",
            "created_at": "2018-11-29 10:31:50",
            "event": "create",
            "destination": "Web Development",
            "destination_type": "Department",
            "perform_by": "admin admin",
            "letter_id": 4
        },
        {
            "id": 6,
            "title": "Title 1",
            "subject": "subject of test one",
            "destino": "Almada",
            "photo": [
                "http://assessment.dev01.squaredbyte.com/upload/5bffc0ca44c7b.png",
                "http://assessment.dev01.squaredbyte.com/upload/5bffc0ca560e9.png",
                "http://assessment.dev01.squaredbyte.com/upload/5bffc0ca66c06.png"
            ],
            "document_number": 1,
            "deadline": "2018-11-28 16:27:00",
            "status": "Pending",
            "created_at": "2018-11-29 10:34:50",
            "event": "create",
            "destination": "admin admin",
            "destination_type": "User",
            "perform_by": "admin admin",
            "letter_id": 6
        },
       ...
       ]
    

###  User Requirements
* Retrieve list of mails from the API
* Display list of mails.
* Show details when user select an item in the list.
* Show photo slider on details screen based on the provided attachment mail photos

### What we expect exactly?
Production ready solution that you are proud of.

### Technical Requirement
* Source code must be stored in a git repository (you can send us github or bitbucket link)
* For public repos:

  - Avoid words `setuptech` and `challenge`
  - Do not copy-paste any part of this file (task, API documentation, etc.)
  - This is needed to prevent other candidates from finding your solution
* App should cache mails (Cached mails should be available offline)
* Could retrieve up to maximum 20 items per API call
* Candidates are free to use any libraries
* Storyboard or XIB is not allowed (Create UI with code only)
*  Must write in the latest Xcode version

### Wireframe
For reference only, you can be creative with design and UI/UX features. 

![List UX/UI](https://fv6.failiem.lv/thumb_show.php?i=8dwzuj7p&view)
![Details UX/UI](https://fv6.failiem.lv/thumb_show.php?i=yzhnc8c7&view)


### Any Questions? We love to get back soon with answers: techchallenge@setup.technology 