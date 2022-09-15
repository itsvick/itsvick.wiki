## 1. GET /framework/:frameworkId?categories=subject  
**Description**: Returns a list of subjects associated with the BMG  
**Existing API**: `/framework/v1/read/:frameworkId?categories=subject`  
**Request:** `/subjects/mh_k-12_1?categories=subject`   
**Response**:  
```js
{
  "result": {
    "framework": {
      "identifier": "mh_k-12_1",
      "code": "mh_k-12_1",
      "name": "State (Maharashtra)",
      "description": "Maharashtra k-12",
      "categories": [
        {
          "identifier": "mh_k-12_1_subject",
          "code": "subject",
          "terms": [
            {
              "identifier": "mh_k-12_1_subject_aarogyavsharirikshikshan",
              "code": "aarogyavsharirikshikshan",
              "translations": null,
              "name": "Aarogya-V-Sharirik Shikshan",
              "description": "Aarogya-V-Sharirik Shikshan",
              "index": 1,
              "category": "subject",
              "status": "Live"
            },
            {
              "identifier": "mh_k-12_1_subject_agriculturescitech",
              "code": "agriculturescitech",
              "translations": null,
              "name": "Agriculture Sci. & Tech.",
              "description": "Agriculture Sci. & Tech.",
              "index": 2,
              "category": "subject",
              "status": "Live"
            },
            {
              "identifier": "mh_k-12_1_subject_shikshaksanhitaswargandh",
              "code": "shikshaksanhitaswargandh",
              "translations": null,
              "name": "Shikshak Sanhita Swargandh",
              "description": "Shikshak Sanhita Swargandh",
              "index": 86,
              "category": "subject",
              "status": "Live"
            }
          ],
          "translations": null,
          "name": "Subject",
          "description": "Subject",
          "index": 4,
          "status": "Live"
        }
      ],
      "type": "K-12",
      "objectType": "Framework"
    }
  }
}
```
## 2. POST /programs
**Description:** Returns a list of programs associated with the given BMGS  
**Request:**  
```js
{
  "board": "mh_k-12_1",
  "medium": "English",
  "gradeLevel": "Class 2",
  "subject": "Biology"
}

```
**Response:**  
```js
{
  "programId": 101,
  "courses": [
    {
      "courseId": "do_90432334",
      "order": 1,
      "criteria": {}
    },
    {
      "courseId": "do_1223456932323",
      "order": 2,
      "criteria": {
        "rule":"0 AND 1",
          "0":{
            "courseId": "do_73839",
            "condition":"completion"
          },
          "1":{
            "courseId": "do_73839",
            "minScore": 0,
            "maxScore": 30
          }
      }
    }
  ]
}
```

## 3. GET /programs/:programId
**Description:** Return Program details of the given program id  
**Request:** `/programs/101`
**Response:**  
```js
{
  "programId": 101,
  "courses": [
    {
      "courseId": "do_90432334",
      "order": 1,
      "criteria": {}
    },
    {
      "courseId": "do_1223456932323",
      "order": 2,
      "criteria": {
        "rule":"0 AND 1",
          "0":{
            "courseId": "do_73839",
            "condition":"completion"
          },
          "1":{
            "courseId": "do_73839",
            "minScore": 0,
            "maxScore": 30
          }
      }
    }
  ]
}
```

## 4. POST /course/score/read
**Description:** Returns the score and progress percentage of the given course  
**Existing API:** `/content/course/v1/content/state/read`  
**Request:**  
```js
{
  "userId": "ae805d04-8130-4a5b-9e1a-25353d361e91",
  "courseId": "do_21361829375840256012366",
  "contentIds": [
      "do_21330379307380736011"
  ],
  "batchId": "01361830429677977623",
  "fields": [
      "progress",
      "score"
  ]
}
```
**Response:**  
```js
{
  "contentList": [
    {
      "lastAccessTime": "2022-09-05 20:30:58:032+0530",
      "contentId": "do_21330379307380736011",
      "batchId": "01361830429677977623",
      "completedCount": 5,
      "progressdetails": null,
      "completionPercentage": null,
      "progress": 100,
      "viewCount": 5,
      "courseId": "do_21361829375840256012366",
      "collectionId": "do_21361829375840256012366",
      "lastCompletedTime": "2022-09-05 20:30:58:061+0530",
      "status": 2,
      "score": [
        {
          "totalMaxScore": 13,
          "lastAttemptedOn": 1662390010232,
          "totalScore": 2,
          "attemptId": "afe6bdc12387219ae084282e6883978f"
        }
      ]
    }
  ]
}
```

## 5. POST /course/score/update  
**Description:** Updates the score of the particular course  
**Request:**  
```js
{
  "userId": "ae805d04-8130-4a5b-9e1a-25353d361e91",
  "contents": [
    {
      "contentId": "do_21330379307380736011",
      "batchId": "01361830429677977623",
      "status": 2,
      "courseId": "do_21361829375840256012366",
      "lastAccessTime": "2022-09-15 14:50:35:346+0530"
    }
  ],
  "assessments": [
    {
      "assessmentTs": 1663233592507,
      "batchId": "01361830429677977623",
      "courseId": "do_21361829375840256012366",
      "userId": "ae805d04-8130-4a5b-9e1a-25353d361e91",
      "attemptId": "6ad9c69940fc09c4d9d4d3d6f078ede5",
      "contentId": "do_21330379307380736011",
      "events": [
        {
          "eid": "ASSESS",
          "ets": 1663233610723,
          "ver": "3.1",
          "mid": "ASSESS:ca33acbb92754e5802e63a8bae9d5d44",
          "actor": {
            "id": "ae805d04-8130-4a5b-9e1a-25353d361e91",
            "type": "User"
          },
          "context": {
            "channel": "0126796199493140480",
            "pdata": {
              "id": "staging.sunbird.portal",
              "ver": "5.0.0",
              "pid": "sunbird-portal.contentplayer"
            },
            "env": "contentplayer",
            "sid": "_2rzAZadhO032RmPjHqhisVzVtuVQOVx",
            "did": "bbbb1038f0cd61e74097830a3c1200ae",
            "cdata": [
              {
                "id": "do_21361829481728409612367",
                "type": "course"
              },
              {
                "type": "batch",
                "id": "01361830429677977623"
              },
              {
                "id": "4357a2f161f2c8e8942d696b9d2fda25",
                "type": "ContentSession"
              },
              {
                "id": "5778fe3f192fdbec82e84bd463333000",
                "type": "PlaySession"
              }
            ],
            "rollup": {
              "l1": "0126796199493140480"
            }
          },
          "object": {
            "id": "do_21330379307380736011",
            "type": "Content",
            "ver": "3",
            "rollup": {
              "l1": "do_21361829481728409612367",
              "l2": "do_21330379307380736011"
            }
          },
          "tags": [
            "0126796199493140480"
          ],
          "edata": {
            "item": {
              "id": "do_213303802611245056112",
              "maxscore": 1,
              "type": "ftb",
              "exlength": 0,
              "params": [
                {
                  "1": "{\"text\":\"9\"}"
                },
                {
                  "eval": "order"
                }
              ],
              "uri": "",
              "title": "Copy of - Copy of - Question",
              "mmc": [],
              "mc": [],
              "desc": ""
            },
            "index": 1,
            "pass": "Yes",
            "score": 1,
            "resvalues": [
              {
                "1": "{\"text\":\"9\"}"
              }
            ],
            "duration": 5
          }
        }
      ]
    }
  ]
}
```
**Response:**  
```js
{
  "do_21330379307380736011": "SUCCESS",
  "01361830429677977623": "SUCCESS"
}
```

## 6. GET /last-accessed-course/:userId  
**Description:**  Returns the last accessed course for a given user  
**Request:**  `/last-accessed-course/ae805d04-8130-4a5b-9e1a-25353d361e91`  
**Response:**  
```js
{
 "courseId": "do_123422121",
 "courseName": "Trigonometry"
}
```

## 7. GET /course/hierarchy/:courseId  
**Description:**  Return the course TOC  
**Request:**  `/course/hierarchy/do_21361829375840256012366`
**Response:**  
```js
{
  "content": {
      "ownershipType": [
          "createdBy"
      ],
      "publish_type": "public",
      "copyright": "tn",
      "se_gradeLevelIds": [
          "tn_k-12_5_gradelevel_class4"
      ],
      "keywords": [],
      "subject": [
          "English"
      ],
      "targetMediumIds": [
          "tn_k-12_5_medium_english"
      ],
      "channel": "01269878797503692810",
      "downloadUrl": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21361829375840256012366/assessment-course_1662389754275_do_21361829375840256012366_1_SPINE.ecar",
      "organisation": [
          "DR B R OMNI INTERNATIONAL2",
          "MPPS GUTTAMEEDA H/W"
      ],
      "language": [
          "English"
      ],
      "mimeType": "application/vnd.ekstep.content-collection",
      "variants": "{\"spine\":{\"ecarUrl\":\"https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21361829375840256012366/assessment-course_1662389754275_do_21361829375840256012366_1_SPINE.ecar\",\"size\":\"53860\"},\"online\":{\"ecarUrl\":\"https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21361829375840256012366/assessment-course_1662389754358_do_21361829375840256012366_1_ONLINE.ecar\",\"size\":\"5977\"}}",
      "body": null,
      "leafNodes": [
          "do_21330379307380736011"
      ],
      "targetGradeLevelIds": [
          "tn_k-12_5_gradelevel_class4"
      ],
      "objectType": "Content",
      "se_mediums": [
          "English"
      ],
      "appIcon": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/collection/do_21361829375840256012366/artifact/do_2133179638019932161330_1625728004097_191121_beckley_superpower_lg.thumb.jpg",
      "children": [
          {
              "lastStatusChangedOn": "2022-09-05T14:51:44.063+0000",
              "parent": "do_21361829375840256012366",
              "children": [
                  {
                      "relationalMetadata": {
                          "relName": "test",
                          "relTrackable": true
                      },
                      "copyright": "Tamil Nadu",
                      "lastStatusChangedOn": "2021-06-18T07:33:56.592+0000",
                      "parent": "do_21361829481728409612367",
                      "licenseterms": "By creating any type of content (resources, books, courses etc.) on DIKSHA, you consent to publish it under the Creative Commons License Framework. Please choose the applicable creative commons license you wish to apply to your content.",
                      "organisation": [
                          "Tamil Nadu"
                      ],
                      "mediaType": "content",
                      "name": "vivek-test",
                      "discussionForum": "{\"enabled\":\"Yes\"}",
                      "createdOn": "2021-06-18T06:36:18.072+0000",
                      "createdFor": [
                          "01269878797503692810"
                      ],
                      "channel": "01269878797503692810",
                      "assets": [],
                      "plugins": "[{\"identifier\":\"org.ekstep.stage\",\"semanticVersion\":\"1.0\"},{\"identifier\":\"org.ekstep.questionset\",\"semanticVersion\":\"1.0\"},{\"identifier\":\"org.ekstep.questionset.quiz\",\"semanticVersion\":\"1.0\"},{\"identifier\":\"org.ekstep.iterator\",\"semanticVersion\":\"1.0\"},{\"identifier\":\"org.ekstep.navigation\",\"semanticVersion\":\"1.0\"},{\"identifier\":\"org.ekstep.questionunit\",\"semanticVersion\":\"1.2\"},{\"identifier\":\"org.ekstep.keyboard\",\"semanticVersion\":\"1.1\"},{\"identifier\":\"org.ekstep.questionunit.ftb\",\"semanticVersion\":\"1.1\"},{\"identifier\":\"org.ekstep.questionunit.mcq\",\"semanticVersion\":\"1.3\"},{\"identifier\":\"org.ekstep.questionunit.mtf\",\"semanticVersion\":\"1.2\"},{\"identifier\":\"org.ekstep.summary\",\"semanticVersion\":\"1.0\"}]",
                      "lastUpdatedOn": "2021-06-18T07:33:56.600+0000",
                      "subject": [
                          "Mathematics"
                      ],
                      "size": 617812,
                      "editorState": "{\"plugin\":{\"noOfExtPlugins\":12,\"extPlugins\":[{\"plugin\":\"org.ekstep.contenteditorfunctions\",\"version\":\"1.2\"},{\"plugin\":\"org.ekstep.keyboardshortcuts\",\"version\":\"1.0\"},{\"plugin\":\"org.ekstep.richtext\",\"version\":\"1.0\"},{\"plugin\":\"org.ekstep.iterator\",\"version\":\"1.0\"},{\"plugin\":\"org.ekstep.navigation\",\"version\":\"1.0\"},{\"plugin\":\"org.ekstep.reviewercomments\",\"version\":\"1.0\"},{\"plugin\":\"org.ekstep.questionunit.mtf\",\"version\":\"1.2\"},{\"plugin\":\"org.ekstep.questionunit.mcq\",\"version\":\"1.3\"},{\"plugin\":\"org.ekstep.keyboard\",\"version\":\"1.1\"},{\"plugin\":\"org.ekstep.questionunit.reorder\",\"version\":\"1.1\"},{\"plugin\":\"org.ekstep.questionunit.sequence\",\"version\":\"1.1\"},{\"plugin\":\"org.ekstep.questionunit.ftb\",\"version\":\"1.1\"}]},\"stage\":{\"noOfStages\":2,\"currentStage\":\"c0c3e568-ba79-48d9-8521-15d392b75ae6\",\"selectedPluginObject\":\"4215060b-b137-43c8-9863-7010ad0dd4d5\"},\"sidebar\":{\"selectedMenu\":\"settings\"}}",
                      "streamingUrl": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/ecml/do_21330379307380736011-latest",
                      "identifier": "do_21330379307380736011",
                      "description": "Enter description for Assessment",
                      "gradeLevel": [
                          "Class 4"
                      ],
                      "ownershipType": [
                          "createdBy"
                      ],
                      "compatibilityLevel": 2,
                      "audience": [
                          "Student"
                      ],
                      "se_boards": [
                          "State (Tamil Nadu)"
                      ],
                      "os": [
                          "All"
                      ],
                      "primaryCategory": "Course Assessment",
                      "appIcon": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21330379307380736011/artifact/do_2132967203810344961149_1623134812444_atalji.thumb.jpg",
                      "SYS_INTERNAL_LAST_UPDATED_ON": "2021-06-18T07:34:02.601+0000",
                      "se_mediums": [
                          "English"
                      ],
                      "downloadUrl": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/ecar_files/do_21330379307380736011/vivek-test_1624001640597_do_21330379307380736011_3.0.ecar",
                      "se_subjects": [
                          "Mathematics"
                      ],
                      "lockKey": "812e94ac-91bd-4196-a6ff-d03cbd5a85e2",
                      "medium": [
                          "English"
                      ],
                      "framework": "tn_k-12_5",
                      "displayScore": true,
                      "posterImage": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_2132967203810344961149/artifact/do_2132967203810344961149_1623134812444_atalji.jpg",
                      "creator": "Content_creator_TN",
                      "versionKey": "1624001636997",
                      "mimeType": "application/vnd.ekstep.ecml-archive",
                      "code": "org.sunbird.odk3G3",
                      "license": "CC BY 4.0",
                      "maxAttempts": 3,
                      "version": 2,
                      "prevStatus": "Review",
                      "contentType": "SelfAssess",
                      "prevState": "Review",
                      "language": [
                          "English"
                      ],
                      "board": "State (Tamil Nadu)",
                      "totalQuestions": 4,
                      "lastPublishedOn": "2021-06-18T07:34:00.597+0000",
                      "totalScore": 13,
                      "objectType": "Content",
                      "lastUpdatedBy": "4cd4c690-eab6-4938-855a-447c7b1b8ea9",
                      "status": "Live",
                      "pragma": [],
                      "createdBy": "4cd4c690-eab6-4938-855a-447c7b1b8ea9",
                      "dialcodeRequired": "No",
                      "lastSubmittedOn": "2021-06-18T07:32:18.480+0000",
                      "idealScreenSize": "normal",
                      "contentEncoding": "gzip",
                      "depth": 2,
                      "consumerId": "b350f619-5eb4-45d5-87ce-fb143ae9f684",
                      "lastPublishedBy": "08631a74-4b94-4cf7-a818-831135248a4a",
                      "topic": [],
                      "se_gradeLevels": [
                          "Class 4"
                      ],
                      "osId": "org.ekstep.quiz.app",
                      "copyrightYear": 2021,
                      "se_FWIds": [
                          "tn_k-12_5"
                      ],
                      "appId": "staging.sunbird.portal",
                      "s3Key": "ecar_files/do_21330379307380736011/vivek-test_1624001640597_do_21330379307380736011_3.0.ecar",
                      "contentDisposition": "inline",
                      "previewUrl": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/ecml/do_21330379307380736011-latest",
                      "artifactUrl": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21330379307380736011/artifact/1624001640397_do_21330379307380736011.zip",
                      "visibility": "Default",
                      "credentials": "{\"enabled\":\"No\"}",
                      "variants": "{\"spine\":{\"ecarUrl\":\"https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/ecar_files/do_21330379307380736011/vivek-test_1624001640730_do_21330379307380736011_3.0_spine.ecar\",\"size\":43418.0}}",
                      "index": 1,
                      "pkgVersion": 3,
                      "idealScreenDensity": "hdpi"
                  }
              ],
              "mediaType": "content",
              "name": "Course Unit 1",
              "discussionForum": {
                  "enabled": "No"
              },
              "createdOn": "2022-09-05T14:51:44.063+0000",
              "channel": "01269878797503692810",
              "generateDIALCodes": "No",
              "lastUpdatedOn": "2022-09-05T14:54:45.024+0000",
              "identifier": "do_21361829481728409612367",
              "ownershipType": [
                  "createdBy"
              ],
              "compatibilityLevel": 1,
              "audience": [
                  "Student"
              ],
              "trackable": {
                  "enabled": "No",
                  "autoBatch": "No"
              },
              "os": [
                  "All"
              ],
              "primaryCategory": "Course Unit",
              "languageCode": [
                  "en"
              ],
              "downloadUrl": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21361829375840256012366/assessment-course_1662389754275_do_21361829375840256012366_1_SPINE.ecar",
              "attributions": [],
              "versionKey": "1662389504063",
              "mimeType": "application/vnd.ekstep.content-collection",
              "code": "becc9118-3285-cfbc-7f91-51da240b2877",
              "license": "CC BY 4.0",
              "leafNodes": [
                  "do_21330379307380736011"
              ],
              "version": 2,
              "contentType": "CourseUnit",
              "language": [
                  "English"
              ],
              "lastPublishedOn": "2022-09-05T14:55:54.081+0000",
              "objectType": "Content",
              "status": "Live",
              "dialcodeRequired": "No",
              "idealScreenSize": "normal",
              "contentEncoding": "gzip",
              "leafNodesCount": 1,
              "depth": 1,
              "osId": "org.ekstep.launcher",
              "contentDisposition": "inline",
              "visibility": "Parent",
              "credentials": {
                  "enabled": "No"
              },
              "variants": "{\"spine\":{\"ecarUrl\":\"https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21361829375840256012366/assessment-course_1662389754275_do_21361829375840256012366_1_SPINE.ecar\",\"size\":\"53860\"},\"online\":{\"ecarUrl\":\"https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21361829375840256012366/assessment-course_1662389754358_do_21361829375840256012366_1_ONLINE.ecar\",\"size\":\"5977\"}}",
              "index": 1,
              "pkgVersion": 1,
              "idealScreenDensity": "hdpi"
          }
      ],
      "primaryCategory": "Course",
      "contentEncoding": "gzip",
      "lockKey": "066c6b25-11c5-4549-afb7-25b930169042",
      "generateDIALCodes": "No",
      "totalCompressedSize": 617812,
      "mimeTypesCount": "{\"application/vnd.ekstep.ecml-archive\":1,\"application/vnd.ekstep.content-collection\":1}",
      "sYS_INTERNAL_LAST_UPDATED_ON": "2022-09-05T14:55:54.275+0000",
      "contentType": "Course",
      "se_gradeLevels": [
          "Class 4"
      ],
      "trackable": {
          "enabled": "Yes",
          "autoBatch": "No"
      },
      "identifier": "do_21361829375840256012366",
      "audience": [
          "Student"
      ],
      "se_boardIds": [
          "tn_k-12_5_board_statetamilnadu"
      ],
      "subjectIds": [
          "tn_k-12_5_subject_english"
      ],
      "toc_url": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_21361829375840256012366/artifact/do_21361829375840256012366_toc.json",
      "visibility": "Default",
      "contentTypesCount": "{\"SelfAssess\":1,\"CourseUnit\":1}",
      "author": "Harish",
      "consumerId": "cb069f8d-e4e1-46c5-831f-d4a83b323ada",
      "childNodes": [
          "do_21330379307380736011",
          "do_21361829481728409612367"
      ],
      "discussionForum": {
          "enabled": "Yes"
      },
      "mediaType": "content",
      "osId": "org.ekstep.quiz.app",
      "lastPublishedBy": "08631a74-4b94-4cf7-a818-831135248a4a",
      "version": 2,
      "se_subjects": [
          "English"
      ],
      "license": "CC BY 4.0",
      "size": 53860,
      "lastPublishedOn": "2022-09-05T14:55:54.081+0000",
      "name": "Assessment Course",
      "attributions": [],
      "targetBoardIds": [
          "tn_k-12_5_board_statetamilnadu"
      ],
      "status": "Live",
      "code": "org.sunbird.yTlS2W",
      "publishError": null,
      "credentials": {
          "enabled": "Yes"
      },
      "description": "Assessment Course",
      "posterImage": "https://sunbirdstagingpublic.blob.core.windows.net/sunbird-content-staging/content/do_2133179638019932161330/artifact/do_2133179638019932161330_1625728004097_191121_beckley_superpower_lg.jpg",
      "idealScreenSize": "normal",
      "createdOn": "2022-09-05T14:49:34.809+0000",
      "reservedDialcodes": {
          "M7N5M9": 0
      },
      "batches": [
          {
              "createdFor": [
                  "01269878797503692810",
                  "01275630005385625639848"
              ],
              "endDate": "2022-10-13",
              "name": "Ongoing",
              "batchId": "01361830429677977623",
              "enrollmentType": "open",
              "enrollmentEndDate": "2022-10-12",
              "startDate": "2022-09-05",
              "status": 1
          }
      ],
      "se_boards": [
          "State (Tamil Nadu)"
      ],
      "targetSubjectIds": [
          "tn_k-12_5_subject_english"
      ],
      "se_mediumIds": [
          "tn_k-12_5_medium_english"
      ],
      "copyrightYear": 2023,
      "contentDisposition": "inline",
      "additionalCategories": [],
      "lastUpdatedOn": "2022-09-05T14:54:45.024+0000",
      "dialcodeRequired": "No",
      "lastStatusChangedOn": "2022-09-05T14:49:34.809+0000",
      "createdFor": [
          "01269878797503692810"
      ],
      "creator": "Harish",
      "os": [
          "All"
      ],
      "flagReasons": null,
      "se_subjectIds": [
          "tn_k-12_5_subject_english"
      ],
      "se_FWIds": [
          "tn_k-12_5"
      ],
      "targetFWIds": [
          "tn_k-12_5"
      ],
      "pkgVersion": 1,
      "versionKey": "1662389685024",
      "idealScreenDensity": "hdpi",
      "framework": "tn_k-12_5",
      "dialcodes": null,
      "depth": 0,
      "s3Key": "content/do_21361829375840256012366/artifact/do_21361829375840256012366_toc.json",
      "lastSubmittedOn": "2022-09-05T14:54:44.670+0000",
      "createdBy": "4cd4c690-eab6-4938-855a-447c7b1b8ea9",
      "compatibilityLevel": 4,
      "leafNodesCount": 1,
      "userConsent": "Yes",
      "resourceType": "Course",
      "orgDetails": {
          "email": null,
          "orgName": "Tamil nadu"
      },
      "licenseDetails": {
          "name": "CC BY 4.0",
          "url": "https://creativecommons.org/licenses/by/4.0/legalcode",
          "description": "For details see below:"
      }
  }
}
```

## 8. POST /next-course  
**Description:**  Returns the next course to unlock for the given user  
**Request:**  
```js
{
 "programId": 101,
 "userId": "ae805d04-8130-4a5b-9e1a-25353d361e91"
}
```
**Response:**  
```js
{
 "courseId": "do_123422121",
 "courseName": "Trigonometry"
}
```

