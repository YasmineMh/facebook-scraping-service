# Facebook Scraping Service

## Description

This project is a guide to build a scraping service using FastAPI and [facebook_page_scraper](https://github.com/shaikhsajid1111/facebook_page_scraper), then store the scraping data in MongoDB, and finally dockerize it.

## Docker 

After cloning this repo, run the following command to start all the services defined in docker-compose.yml which are 'scraping service' and 'mongodb'.
```bash
sudo docker-compose up
```

## Details & Outputs

- To test the service, we created a Facebook page [Generalsoftwareengineeringposts](https://www.facebook.com/Generalsoftwareengineeringposts-102394349277873/) containing 10 posts.


- We created a GET HTTP method to start the scraping of the mentioned FB page. The output of "http://127.0.0.1:8008/default_scraping" is (one of the 10 posts shown):

```json
{
  "pfbid02jZNYtix1Vu3ocetkE7QDQ1tZCvko5vNQ5AnirvTPvDWsv3K89yQdPQhQyYknGvXMl": {
    "name": "Generalsoftwareengineeringposts",
    "shares": 0,
    "reactions": {"likes": 0, "loves": 0, "wow": 0, "cares": 0, "sad": 0, "angry": 0, "haha": 0},
    "reaction_count": 0,
    "comments": 0,
    "content": "PHP is widely used for server-side web development, when a website frequently requests information from a server. ...",
    "posted_on": "2022-08-30T07:12:34.648493",
    "video": "",
    "image": [],
    "post_url": "https://www.facebook.com/permalink.php?story_fbid=pfbid02jZNYtix1Vu3ocetkE7QDQ1tZCvko5vNQ5AnirvTPvDWsv3K89yQdPQhQyYknGvXMl&id=102394349277873"
  },
  ...
}
```

- Also, we created a POST HTTP method to start the scraping of a custom FB page using the following command:

```bash
curl -X POST -H "Content-type: application/json" -d "{\"page_name\" : \"Generalsoftwareengineeringposts-102394349277873\"}" "127.0.0.1:8008/custom_scraping"
```

- Then to check the scraping data stored in mongodb, you need to go to "http://127.0.0.1:8008/display_raw_documents":

```json
{
  "pages": [
    {
      "Page": "Generalsoftwareengineeringposts-102394349277873",
      "data": {
        "pfbid02jZNYtix1Vu3ocetkE7QDQ1tZCvko5vNQ5AnirvTPvDWsv3K89yQdPQhQyYknGvXMl": {
          "name": "Generalsoftwareengineeringposts",
          "shares": 0,
          "reactions": {"likes": 0, "loves": 0, "wow": 0, "cares": 0, "sad": 0, "angry": 0, "haha": 0},
          "reaction_count": 0,
          "comments": 0,
          "content": "PHP is widely used for server-side web development, ...",
          "posted_on": "2022-08-30T07:12:34.648493",
          "video": "",
          "image": [],
          "post_url": "https://www.facebook.com/permalink.php?story_fbid=..."
        },
        ...
      }
    }
  ]
}
```


- And to check the scraping data posts stored in mongodb, you need to go to "http://127.0.0.1:8008/display_cleaned_documents":

```json
{
  "pages": [
    {
      "Page": "Generalsoftwareengineeringposts-102394349277873",
      "Posts": [
        {
          "Post id": "pfbid02jZNYtix1Vu3ocetkE7QDQ1tZCvko5vNQ5AnirvTPvDWsv3K89yQdPQhQyYknGvXMl",
          "Content": "PHP is widely used for server-side web development, ..."
        },
        ...
      ]
    }
  ]
}
```


## Test (CI)

To test the APIs, we used pytest python library. we created some unit tests in "test_app.py".

We can confirm locally that the tests pass by running:
```bash
python -m pytest
```

But, We'd like to run those unit tests on every push and pull request (we created 'testbranch' branch for this) such that we don't accidentally introduce code that breaks them.

To set that up, we are going to use GitHub Actions by creating a file in our repository over at .github/workflows/unit-tests.yml.

So, in the previous file, we checked the code style using flake8 and python tests.


## Contributing
The main branch contain the last tested version.

Pull requests are welcome. 

Please make sure to create a new branch and push new changes there.

