# Introduction to policies

* [What are policies?](#whatare)
* [List of available policies](#what)
* [What do I need to know about policies?](#about)
* [Adding and configuring policies](#adding)
* [##Configuring the Apigee-based policies](#configuring)
* [Programmatic access to policies](#programmatic)

a127 enables you to add and configure certain API behavior without writing any code, by using 'policies'. 

<a name="whatare"></a>## What are policies?(#whatare)
A policy is like a module that implements a specific, limited management function. Policies are designed to let you add common types of management capabilities to an API easily and reliably. a127 policies provide features like security, rate-limiting, and analytics, saving you from having to code and maintain this functionality on your own. 

<a name="what"></a>## List of available policies

Available polices are:

* [Quota](#quota)
* [Spike arrest](#spike)
* [OAuth 2.0](#oauth)
* [API key](#apikey)
* [Basic auth](#basic)
* [Cache](#cache)
* [Analytics](#analytics)

<a name="quota"></a>### Quota

A quota specifies the number of request messages that an app is allowed to submit to an API over the course of a time unit of hours, minutes, or days.

For details, see [Adding a quota policy](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Quota).

<a name="spike"></a>### Spike arrest

A Spike Arrest policy protects against traffic spikes. It throttles the number of requests processed by an API proxy and sent to a backend, protecting against performance lags and downtime.

For details, see [Adding a spike arrest policy](https://github.com/apigee-127/a127-documentation/wiki/Spike-Arrest-Quick-Start). 

<a name="oauth"></a>### OAuth 2.0

OAuth 2.0 provides a way for apps to gain limited access to a user's protected resources. For a good introduction, see [Introduction to OAuth 2.0](http://apigee.com/docs/api-services/content/oauth-introduction). You add OAuth security to an a127 API by adding and configuring the OAuth policy. 

For details, see [Adding Apigee OAuth 2.0 to an API](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Apigee-OAuth).

<a name="apikey"></a>### API key

See [Using API key authentication with the Apigee provider](https://github.com/apigee-127/a127-documentation/wiki/security-apikey-apigee).

<a name="basic"></a>### Basic auth

See [Using basic authentication with the Apigee provider](https://github.com/apigee-127/a127-documentation/wiki/security-basic-auth-apigee).

<a name="cache"></a>### Cache

Caching saves the response to a specific API request so that it can be automatically returned without the need to hit the backend service or re-execute controller logic.

For details, see [Adding a cache policy](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Caching).

<a name="analytics"></a>### Analytics

You can plug your a127 API directly into the Apigee Edge Analytics system. Edge Analytics gives you a wealth of feedback about your APIs, including performance data, API traffic patterns, developer information, error reports, geographical data, and much more. You can access this information through the [Apigee Edge Analytics dashboards](http://apigee.com/docs/analytics-services/content/analytics-dashboards). 

To access Apigee Analytics, you must use the `volos-analytics-apigee` module. 

For details, see [Adding Apigee Analytics to your API](https://github.com/apigee-127/a127-documentation/wiki/Quick-Start:-Add-Apigee-Analytics).


<a name="about"></a>## What do I need to know about policies?

Policies are implemented through [Volos.js modules](https://github.com/apigee-127/volos). All you need to do is select the policy you wish to use, include the appropriate volos module in your a127 project, and configure the policy in the `swagger.yaml` file. 

Volos.js provides policy modules that require an Apigee Edge account and connection, in-memory implementations that do not require any outside connections, and [Redis-based](http://redis.io/) implementations that require the presence of a Redis key/value server. 

<a name="adding"></a>## Adding and configuring policies

For example, to include a "quota" policy (a policy that provides rate-limiting for an API), you need to install the `volos-quota-apigee`, `volos-quota-memory` or `volos-quota-redis` module in your project. The easiest way to do this is to add the module to `package.json` and run `npm install`. 

Then, in `swagger.yaml`, you add the (memory-based) policy like this:

```yaml
      a127-services:
        quota:     
          provider: volos-quota-memory
          options:
             timeUnit: minute
             interval: 1
             allow: 2 
```

And apply it to a path, like this:

```yaml
     /hello:
        # binds a127 app logic to a route
        x-swagger-router-controller: hello_world
        x-a127-apply:
          quota: {}
```


<a name="configuring"></a>## Configuring the Apigee-based policies

If you want to use Apigee-based policies, such as a quota policy with the `volos-quota-apigee` module, you need to do a few extra steps. Basically, you need to have a RemoteProxy service configured. This service provides the "conduit" through which your a127 proxy communicates with Apigee Edge, and thereby, is able to use Edge services like quota, cache, oauth and so on. 

Note: Apigee-based policies are the best choice when you intend to deploy your a127 proxies to Apigee Edge. 

To use Apigee-based policies, you need to:

1. Create and select an a127 account that is configured with the `apigee` provider. 
2. Create a RemoteProxy service and bind it to your a127 project. 
3. Configure the policy in the `swagger.yaml` file. 
    a. You must configure a `key` and `uri` parameter, like this, substituting the name of the RemoteProxy service you created:

```yaml
    x-a127-config:
      remote-proxy-service-name.key: &apigeeProxyKey CONFIGURED
      remote-proxy-service-name.uri: &apigeeProxyUri CONFIGURED
```
  
  b. Configure the policy service, like this, with references to the key and uri values, as well as other config options:

    ```yaml
          a127-services:
            quota:     
              provider: volos-quota-apigee
              options:
                key: *apigeeProxyKey
                uri: *apigeeProxyUri
                timeUnit: minute
                interval: 1
                allow: 2 
    ```

   c. And apply it to a path, like this:

```yaml
     /hello:
        # binds a127 app logic to a route
        x-swagger-router-controller: hello_world
        x-a127-apply:
          quota: {}
```


    This topic briefly describes the a127 policies and refers to more detailed docs on each one.


<a name="programmatic"></a>## Programmatic access to policies

You can access policies and set policy values in helper functions. For information, see [Understanding helper functions](https://github.com/apigee-127/a127-documentation/wiki/Helper-functions).