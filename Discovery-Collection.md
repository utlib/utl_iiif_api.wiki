Reference: https://iiif.library.utoronto.ca/presentation/v2/#!/Discovery_ActivityStreams/DiscoveryGet2

Reference: https://github.com/IIIF/discovery/blob/crawling/source/api/harvest/0.1/index.md

The `Discovery Collection` endpoint can be viewed at `/discovery`. 

(Example):

```json
{
  "@context": [
    "http://iiif.io/api/presentation/3/context.json",
    "https://www.w3.org/ns/activitystreams"
  ],
  "id": "http://localhost:8000/discovery",
  "label": "University of Toronto IIIF Discovery Collection",
  "type": "Collection",
  "total": 331,
  "first": {
    "id": "http://localhost:8000/discovery-1",
    "type": "CollectionPage"
  },
  "last": {
    "id": "http://localhost:8000/discovery-17",
    "type": "CollectionPage"
  }
}
```