```
{
  "pipeline": {
    "name": "[SHORT-NAME]_regularized_data"
  },
  "transform": {
    "cmd": ["Rscript","/flow.rglr.R","DirIn=$DIR_IN","DirOut=/pfs/out","DirRglr=data","FileSchmRglr=$FILE_SCHEMA_RGLR","MethRglr=CybiEc","WndwRglr=Trlg","IdxWndw=IdxWndwMin"],
    "image": "quay.io/battelleecology/neon-is-rglr-r:v0.0.22",
    "image_pull_secrets":["battelleecology-quay-read-all-pull-secret"],
    "env": {
      "LOG_LEVEL": "DEBUG"
    }  
  },
  "input": {
    "cross": [
      {
        "pfs": {
          "name": "DIR_IN",
          "repo": "[SHORT-NAME]_calibrated_data",
          "glob": "/[SENSOR]/*/*"
        }
      },
      {
        "pfs": {
          "name": "FILE_SCHEMA_RGLR",
          "repo": "avro_schemas",
          "glob": "/dp0p/[SENSOR]_calibrated_wo_source.avsc"
        }
      }
    ]
  },
  "enable_stats": false,
  "standby": true,
  "parallelism_spec": {
    "constant": "2"
  },
  "resource_requests": {
      "memory": "20M",
      "cpu": 0.25
  }
}
```
## the avro schema
```
{
  "type": "record",
  "name": "[SENSOR]_calibrated_wo_source",
  "namespace": "org.neonscience.schema.dp0p",
  "doc": "[FULL SENSOR NAME] without source id.",
  "fields": [
    {
      "name": "readout_time",
      "type": {
        "type": "long",
        "logicalType": "timestamp-millis"
      },
      "doc": "Timestamp of readout expressed in milliseconds since epoch"
    },
    {
      "name": "[TERM]",
      "type": [
        "null",
        "float"
        ],
      "default": null,
      "doc": "[FIELD DOCUMENTATION]",
      "__neon_units": "[UNIT]"
    }
    ]
}
```


For example, here is the field information for the PRT, 
```
 "name": "temp",
      "type": [
        "null",
        "float"
        ],
      "default": null,
      "doc": "The temperature measured by the PRT as determined by applying the calibration polynomial coefficients to the measured resistance.",
      "__neon_units": "celcius"
```