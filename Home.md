Early thoughts

* Further separate archive and IIIF with a triple store
  - Archive would deposit data to populate the triple store with JHU data
  - Archive code could have a long-lived thread that monitors the archive for changes,
    on change it could transform the new data to IIIF and deposit into the triple store
* IIIF endpoint would be augmented with CRUD functions
  - IIIF endpoint interacts ONLY with triple store
  - Triple store could interact with archive to preserve data? With current setup, this is not necessary
    since the triple store can be backed up. This means the archive is read only.

## Tech possibilities

### Triple Stores
* Jena (https://jena.apache.org/) : open source
* MarketLogic (http://www.marklogic.com/) : 'free' developer license