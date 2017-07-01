# Cybozu URL Shortener Project (CUS)

## Overview

A web service allows user to shorten a URL.

Example:
- An original URL:

        http://www.example.com/d/18Xcx40iIwiWt0Y9IfSanTGwwgY6XlghHK7Sfv9eU/pub?start=false&loop=false&delayms=3000&slide=id.g634a780fe_00

- A shorten URL:

        http://cus.dev.cybozu.xyz/Wf94v9

## Functions

1. This service does not require user to authenticate to use features of the service.

2. User can create a short URL from a web page of this service.

3. When a short URL is opened, this service will redirect user to the web page of the original URL.

4. User can know the analytics data for the access from a short URL that user creates.

    4.1. To view the analytics data, user accesss to the short URL with a plus (+) appended at the end of the short URL.

    Example:
    - A shorten URL:

           http://cus.dev.cybozu.xyz/Wf94v9
    
    - A URL to view the analytics data:
    
            http://cus.dev.cybozu.xyz/Wf94v9+

    4.2 The analytics data contains the following information.
    - Creation time of the short URL
    - Original URL
    - Total Click
    - Browsers

    4.3 Charts
    - Analytics data can be displayed on charts.
    - User can specify a timeframe to display the analytics data on the chart.
    e.g 2 hours, day, month, year, all time.

5. Extension for browser

    Develop an extension for Google Chrome that allows user can create a short URL of the current web page that user is viewing on the browser by just one click.

## Deployment Requirements

- This service can be easily deployed on a linux server.

Note:
- The domain of the server running this service will be registered by Cybozu.
- The server and the domain deploying this service will be given to developers of this project.

## Development Requirements

- Source code of the project will be stored on github.com in the below repository.

   https://github.com/orgs/cvn-intern-2017/cus

- You can freely to choose a programming language, 3rd party library and framework to develop this project. However the libraries, frameworks which are used that must be open source and freely be used for commercial product.

- You're allowed use only free software to develop the project.