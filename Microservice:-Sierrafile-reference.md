# Sierrafile reference

The Sierrafile is a JSON-formatted configuration that specifies the setup of the containers and pipelines for each individual service.

This file describes the structure of a Sierrafile.

## environment

The `environment` section is used to specify environment variables that are used by your services. Environment variables are specified as key-value pairs. There are three types:

1. Normal - Any environment variable where the value is a string is a normal environment variable.
2. Sensitive - Any environment variable where the value is `null` is a sensitive environment variable. These are ideal for environment variables that contain passwords. These will be added as parameters to the template so that they may be specified at stack creation time.
3. Endpoint - Any environment variable where the value contains the string `{ENDPOINT}` is an endpoint environment variable. The actual environment variable that will be used will replace `{ENDPOINT}` with the DNS name of the load balancer that routes traffic to all of the containers.

## default

The `default` section is used to specify defaults for all services. See the [services](#services) section for more details on what properties can be specified.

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
      "user": "revaturelabs",
      "branch": "development"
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
        "repo": "caliber-config"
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
        "repo": "caliber-eureka"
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
        "repo": "caliber-zuul"
      }
    },
    "CaliberTrainingService": {
      "container": {
        "image": "revaturesierra/caliber-training-service",
        "port": 9898
      },
      "pipeline": {
        "repo": "caliber-training-service"
      }
    },
    "CaliberDocumentService": {
      "container": {
        "image": "revaturesierra/caliber-document-service",
        "port": 9000
      },
      "pipeline": {
        "repo": "caliber-document-service"
      }
    }
  }
}
```