## Get info about a tag ##

> `public access`

    getTag($name)

Example response:

    {
      "data": {
        "media_count": 472,
        "name": "nofilter",
      }
    }

## Get a recently tagged media ##

> `public access`

    getTagMedia($name)

Example response:

    {
      "data": [{
        "type": "image",
        "filter": "Earlybird",
        "tags": ["snow"],
        "comments": {
          "data": [{
             "created_time": "1296703540",
             "text": "Snow",
             "from": {
              "username": "emohatch",
              "username": "Dave",
              "id": "1242695"
            },
            "id": "26589964"
          },
          {
            "created_time": "1296707889",
            "text": "#snow",
            "from": {
              "username": "emohatch",
              "username": "Emo Hatch",
              "id": "1242695"
            },
            "id": "26609649"
          }],
          "count": 3
        }
        "caption": {
          "created_time": "1296703540",
          "text": "#Snow",
          "from": {
            "username": "emohatch",
            "id": "1242695"
          },
          "id": "26589964"
        },
        "likes": {
          "count": 1,
          "data": [{
            "username": "mikeyk",
            "full_name": "Mike Krieger",
            "id": "4",
            "profile_picture": "http://distillery.s3.amazonaws.com/profiles/profile_1242695_75sq_1293915800.jpg"
          }]
        },        
        "link": "http://instagr.am/p/BWl6P/",
        "user": {
          "username": "emohatch",
          "profile_picture": "http://distillery.s3.amazonaws.com/profiles/profile_1242695_75sq_1293915800.jpg",
          "id": "1242695",
          "full_name": "Dave"
        },
        "created_time": "1296703536",
        "images": {
          "low_resolution": {
            "url": "http://distillery.s3.amazonaws.com/media/2011/02/02/f9443f3443484c40b4792fa7c76214d5_6.jpg",
            "width": 306,
            "height": 306
          },
          "thumbnail": {
            "url": "http://distillery.s3.amazonaws.com/media/2011/02/02/f9443f3443484c40b4792fa7c76214d5_5.jpg",
            "width": 150,
            "height": 150
          },
          "standard_resolution": {
            "url": "http://distillery.s3.amazonaws.com/media/2011/02/02/f9443f3443484c40b4792fa7c76214d5_7.jpg",
            "width": 612,
            "height": 612
          }
        },
        "id": "22699663",
        "location": null
      },
      ...
      ]
    }

## Search for tags by name ##

> `public access`

    searchTags()

Example response:

    {
      "data": [{
        "media_count": 3045,
        "name": "snow",
      },
      {
        "media_count": 79,
        "name": "snowman",
      },
      {
        "media_count": 40,
        "name": "snowday",
      },
      {
        "media_count": 29,
        "name": "snowy",
      }]
    }


**Public user methods**

All tag methods require only a `client_id`, so you can setup the class with:
`new Instagram('YOUR_APP_KEY')`