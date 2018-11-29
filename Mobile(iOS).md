
# SETUP TECH Mobile Developer Technical Challenge

### Business Requirement
As an user I want to be able to see a list of my mails, including mail attachment photo, title and date. I also want to be able to see the mail details on the details screen and full description when I click on the mails list item.

### API Specification
### Get list of Mails

* Protocol `HTTPS`
* Hostname `https://mail-management.dev01.squaredbyte.com`
* Method `GET`
* Endpoint `/api/letterlist`
*  Query String Parameters
    - offset

      * Description: Starting index.
      * Data type: Integer.
    - limit

      *  Description: Number of items requested
      *  Data type: Integer.

 * Response example: HTTP code 200[


            {
                "id": 41,
                "title": "test",
                "subject": "6g",
                "destino": "gu",
                "photo": [
                    "https://mail-management.dev01.squaredbyte.com/upload/5bfe5e90662de.jpg"
                ],
                "document_number": 53,
                "deadline": "2018-11-30 00:00:00",
                "status": "Pending",
                "created_at": "2018-11-28 09:23:28",
                "event": "create",
                "destination": "Tiago Pereira",
                "destination_type": "User",
                "perform_by": "admin admin",
                "letter_id": 41
            },
            {
                "id": 40,
                "title": "Hello",
                "subject": "Test",
                "destino": "345",
                "photo": [
                    "https://mail-management.dev01.squaredbyte.com/upload/5bfe5aeec4541.jpg"
                ],
                "document_number": 45,
                "deadline": "2018-11-23 00:00:00",
                "status": "Pending",
                "created_at": "2018-11-28 09:07:58",
                "event": "create",
                "destination": "Recursos Humanos",
                "destination_type": "Department",
                "perform_by": "admin admin",
                "letter_id": 40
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


### Do you have any Questions? We love to get back to you soon with answers: techchallenge@setup.technology 