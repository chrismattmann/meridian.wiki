###Creating an index

```bash
curl -X POST "http://ES-INDEX-URL/INDEX-NAME"
```

###Genrating Mapping

```bash
curl -X POST -d '
{
  "docs": {
    "properties": {
      "dates": {
        "type": "nested",
        "properties": {
          "count": {
            "type": "long"
          },
          "name": {
            "type": "long"
          }
        }
      },
      "entities": {
        "type": "nested",
        "properties": {
          "count": {
            "type": "long"
          },
          "name": {
            "type": "string",
            "fields": {
              "raw": {
                "type": "string",
                "index": "not_analyzed",
                "null_value": "NULL"
              }
            }
          }
        }
      },
      "geo": {
        "type": "nested",
        "properties": {
          "admin1Code": {
            "type": "string",
            "fields": {
              "raw": {
                "type": "string",
                "index": "not_analyzed",
                "null_value": "NULL"
              }
            }
          },
          "admin2Code": {
            "type": "string",
            "fields": {
              "raw": {
                "type": "string",
                "index": "not_analyzed",
                "null_value": "NULL"
              }
            }
          },
          "countryCode": {
            "type": "string",
            "fields": {
              "raw": {
                "type": "string",
                "index": "not_analyzed",
                "null_value": "NULL"
              }
            }
          },
          "location": {
            "type": "geo_point",
            "lat_lon": true,
            "geohash": true
          },
          "name": {
            "type": "string",
            "fields": {
              "raw": {
                "type": "string",
                "index": "not_analyzed",
                "null_value": "NULL"
              }
            }
          }
        }
      },
      "id": {
        "type": "string"
      },
      "locations": {
        "type": "geo_point",
        "lat_lon": true,
        "geohash": true
      },
      "metadata": {
        "properties": {
          "AAPL:Keywords": {
            "type": "string"
          },
          "Application-Name": {
            "type": "string"
          },
          "Author": {
            "type": "string"
          },
          "CDRDocNum": {
            "type": "string"
          },
          "Category": {
            "type": "string"
          },
          "Character Count": {
            "type": "string"
          },
          "Comments": {
            "type": "string"
          },
          "Company": {
            "type": "string"
          },
          "Content-Encoding": {
            "type": "string"
          },
          "Content-Length": {
            "type": "string"
          },
          "Content-Type": {
            "type": "string"
          },
          "ContentTypeId": {
            "type": "string"
          },
          "Created": {
            "type": "string"
          },
          "Creation-Date": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "CreationDate--Text": {
            "type": "string"
          },
          "Department of CommerceDocument Classification": {
            "type": "string"
          },
          "DraftPages": {
            "type": "string"
          },
          "Edit-Time": {
            "type": "string"
          },
          "JobNo": {
            "type": "string"
          },
          "Keywords": {
            "type": "string"
          },
          "Last-Author": {
            "type": "string"
          },
          "Last-Modified": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "Last-Printed": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "Last-Save-Date": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "LastSaved": {
            "type": "string"
          },
          "Manager": {
            "type": "string"
          },
          "ModDate--Text": {
            "type": "string"
          },
          "NCCL_075-56001-14-100": {
            "type": "string"
          },
          "NCCL_075-56001-14-99": {
            "type": "string"
          },
          "NCCL_DocId": {
            "type": "string"
          },
          "Operator": {
            "type": "string"
          },
          "Page-Count": {
            "type": "string"
          },
          "Revision-Number": {
            "type": "string"
          },
          "SourceModified": {
            "type": "string"
          },
          "Style": {
            "type": "string"
          },
          "Symbol1": {
            "type": "string"
          },
          "Template": {
            "type": "string"
          },
          "TitusGUID": {
            "type": "string"
          },
          "Version": {
            "type": "string"
          },
          "Word-Count": {
            "type": "string"
          },
          "X-Parsed-By": {
            "type": "string"
          },
          "X-TIKA:embedded_resource_path": {
            "type": "string"
          },
          "X-TIKA:parse_time_millis": {
            "type": "string"
          },
          "XPressPrivate": {
            "type": "string"
          },
          "_AdHocReviewCycleID": {
            "type": "string"
          },
          "_AuthorEmail": {
            "type": "string"
          },
          "_AuthorEmailDisplayName": {
            "type": "string"
          },
          "_DocHome": {
            "type": "string"
          },
          "_EmailSubject": {
            "type": "string"
          },
          "_NewReviewCycle": {
            "type": "string"
          },
          "_PreviousAdHocReviewCycleID": {
            "type": "string"
          },
          "_ReviewingToolsShownOnce": {
            "type": "string"
          },
          "access_permission:assemble_document": {
            "type": "string"
          },
          "access_permission:can_modify": {
            "type": "string"
          },
          "access_permission:can_print": {
            "type": "string"
          },
          "access_permission:can_print_degraded": {
            "type": "string"
          },
          "access_permission:extract_content": {
            "type": "string"
          },
          "access_permission:extract_for_accessibility": {
            "type": "string"
          },
          "access_permission:fill_in_form": {
            "type": "string"
          },
          "access_permission:modify_annotations": {
            "type": "string"
          },
          "comment": {
            "type": "string"
          },
          "cp:revision": {
            "type": "string"
          },
          "cp:subject": {
            "type": "string"
          },
          "created": {
            "type": "string"
          },
          "creator": {
            "type": "string"
          },
          "date": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "dc:creator": {
            "type": "string"
          },
          "dc:description": {
            "type": "string"
          },
          "dc:format": {
            "type": "string"
          },
          "dc:subject": {
            "type": "string"
          },
          "dc:title": {
            "type": "string"
          },
          "dcterms:created": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "dcterms:modified": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "description": {
            "type": "string"
          },
          "embeddedResourceType": {
            "type": "string"
          },
          "extended-properties:Application": {
            "type": "string"
          },
          "extended-properties:Company": {
            "type": "string"
          },
          "extended-properties:Template": {
            "type": "string"
          },
          "meta:author": {
            "type": "string"
          },
          "meta:character-count": {
            "type": "string"
          },
          "meta:creation-date": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "meta:keyword": {
            "type": "string"
          },
          "meta:last-author": {
            "type": "string"
          },
          "meta:page-count": {
            "type": "string"
          },
          "meta:print-date": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "meta:save-date": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "meta:word-count": {
            "type": "string"
          },
          "modified": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "pdf:PDFExtensionVersion": {
            "type": "string"
          },
          "pdf:PDFVersion": {
            "type": "string"
          },
          "pdf:encrypted": {
            "type": "string"
          },
          "pdfa:PDFVersion": {
            "type": "string"
          },
          "pdfaid:conformance": {
            "type": "string"
          },
          "pdfaid:part": {
            "type": "string"
          },
          "producer": {
            "type": "string"
          },
          "resourceName": {
            "type": "string"
          },
          "subject": {
            "type": "string"
          },
          "title": {
            "type": "string"
          },
          "trapped": {
            "type": "string"
          },
          "w:comments": {
            "type": "string"
          },
          "xmp:CreatorTool": {
            "type": "string"
          },
          "xmpMM:DerivedFrom:DocumentID": {
            "type": "string"
          },
          "xmpMM:DerivedFrom:InstanceID": {
            "type": "string"
          },
          "xmpMM:DocumentID": {
            "type": "string"
          },
          "xmpMM:History:Action": {
            "type": "string"
          },
          "xmpMM:History:InstanceID": {
            "type": "string"
          },
          "xmpMM:History:SoftwareAgent": {
            "type": "string"
          },
          "xmpMM:History:When": {
            "type": "date",
            "format": "strict_date_optional_time||epoch_millis"
          },
          "xmpTPg:NPages": {
            "type": "string"
          }
        }
      },
      "mime-type": {
        "type": "string",
        "fields": {
          "raw": {
            "type": "string",
            "index": "not_analyzed",
            "null_value": "NULL"
          }
        }
      },
      "places": {
        "type": "nested",
        "properties": {
          "count": {
            "type": "long"
          },
          "name": {
            "type": "string",
            "fields": {
              "raw": {
                "type": "string",
                "index": "not_analyzed",
                "null_value": "NULL"
              }
            }
          }
        }
      },
      "quantities": {
        "type": "nested",
        "properties": {
          "normalizedQuantity": {
            "type": "long"
          },
          "normalizedUnit": {
            "type": "nested",
            "properties": {
              "name": {
                "type": "string",
                "fields": {
                  "raw": {
                    "type": "string",
                    "index": "not_analyzed",
                    "null_value": "NULL"
                  }
                }
              },
              "normalizedQuantity": {
                "type": "long"
              },
              "parsedValue": {
                "type": "long"
              },
              "system": {
                "type": "string",
                "index": "no",
                "fields": {
                  "name": {
                    "type": "string"
                  },
                  "raw": {
                    "type": "string",
                    "index": "not_analyzed",
                    "null_value": "NULL"
                  }
                }
              },
              "type": {
                "type": "string",
                "index": "no",
                "fields": {
                  "name": {
                    "type": "string"
                  },
                  "raw": {
                    "type": "string",
                    "index": "not_analyzed",
                    "null_value": "NULL"
                  }
                }
              }
            }
          },
          "offsetEnd": {
            "type": "long"
          },
          "offsetStart": {
            "type": "long"
          },
          "parsedValue": {
            "type": "long"
          },
          "rawUnit": {
            "type": "nested",
            "properties": {
              "name": {
                "type": "string",
                "fields": {
                  "raw": {
                    "type": "string",
                    "index": "not_analyzed",
                    "null_value": "NULL"
                  }
                }
              },
              "normalizedQuantity": {
                "type": "long"
              },
              "offsetEnd": {
                "type": "long"
              },
              "offsetStart": {
                "type": "long"
              },
              "parsedValue": {
                "type": "long"
              },
              "system": {
                "type": "string",
                "index": "no",
                "fields": {
                  "name": {
                    "type": "string"
                  },
                  "raw": {
                    "type": "string",
                    "index": "not_analyzed",
                    "null_value": "NULL"
                  }
                }
              },
              "type": {
                "type": "string",
                "index": "no",
                "fields": {
                  "name": {
                    "type": "string"
                  },
                  "raw": {
                    "type": "string",
                    "index": "not_analyzed",
                    "null_value": "NULL"
                  }
                }
              }
            }
          },
          "rawValue": {
            "type": "string"
          },
          "type": {
            "type": "string"
          }
        }
      }
    }
  }
}' "http://ES-INDEX-URL/INDEX-NAME/docs/_mapping"
```
