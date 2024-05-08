```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Backend Configuration Schema",
  "type": "object",
  "properties": {
    "data": {
      "type": "object",
      "properties": {
        "firebaseRealtimeDatabaseURL": {
          "type": "string",
          "format": "uri"
        },
        "dataIDs": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "collections": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      },
      "required": ["firebaseRealtimeDatabaseURL", "dataIDs", "collections"]
    },
    "rules": {
      "type": "object",
      "properties": {
        "securityRules": {
          "type": "string"
        }
     

