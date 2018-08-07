# Sierrafile reference

The Sierrafile is a JSON-formatted configuration that specifies the setup of the containers and pipelines for each individual service.

This file describes the structure of a Sierrafile.

## environment

## default

The `default` section is used to specify defaults for all services.

## services

### container

* `image`: Required. The Docker image name from Dockerhub. May include tag.
* `port`: Required. The port that this service serves to. A given port can only be used by an single service.
* `count`: Optional. The number of replicas to make for this service. Default is 1.
* `cpu`: Optional. The amount of vCPU to allocate to each replica for this service.
* `memory`: Optional. The amount of memory to allocate to each replica for this service.

### pipeline

* `user`: Required.
* `repo`: Required.
* `branch`: Required.
* `enable`: Optional.

### environment

This is a list of strings, where each string is a key from the top-level `environment` section. The environment variable must exist in the top-level `environment` section.

## Example

```json
{
  "environment": {
    "CALIBER_CONFIG_GIT_URI": "https://gitlab.com/revalution/caliber-configuration.git",
    "CALIBER_CONFIG_GIT_USERNAME": null,
    "CALIBER_CONFIG_GIT_PASSWORD": null,
    "CALIBER_CONFIG_SERVER_URL": "http://{ENDPOINT}:8888/",
    "CALIBER_EUREKA_SERVER_URL": "http://{ENDPOINT}:8761/eureka/"
  },
  "default": {
    "container": {
      "cpu": 256,
      "memory": 512
    },
    "pipeline": {
      "user": "goeppes",
      "branch": "master"
    },
    "environment": [
      "CALIBER_CONFIG_SERVER_URL",
      "CALIBER_EUREKA_SERVER_URL"
    ]
  },
  "services": {
    "CaliberConfig": {
      "container": {
        "image": "revaturesierra/caliber-config",
        "port": 8888
      },
      "pipeline": {
        "repo": "revaturelabs/caliber-config"
      },
      "environment": [
        "CALIBER_CONFIG_GIT_URI",
        "CALIBER_CONFIG_GIT_USERNAME",
        "CALIBER_CONFIG_GIT_PASSWORD"
      ]
    },
    "CaliberEureka": {
      "container": {
        "image": "revaturesierra/caliber-eureka",
        "port": 8761
      },
      "pipeline": {
        "repo": "revaturelabs/caliber-eureka"
      },
      "environment": [
        "CALIBER_CONFIG_SERVER_URL"
      ]
    },
    "CaliberZuul": {
      "container": {
        "image": "revaturesierra/caliber-zuul",
        "port": 9999
      },
      "pipeline": {
        "repo": "revaturelabs/caliber-zuul"
      }
    },
    "CaliberTrainingService": {
      "container": {
        "image": "revaturesierra/caliber-training-service",
        "port": 9898
      },
      "pipeline": {
        "repo": "revaturelabs/caliber-training-service"
      }
    },
    "CaliberDocumentService": {
      "container": {
        "image": "revaturesierra/caliber-document-service",
        "port": 9000
      },
      "pipeline": {
        "repo": "revaturelabs/caliber-document-service"
      }
    }
  }
}
```