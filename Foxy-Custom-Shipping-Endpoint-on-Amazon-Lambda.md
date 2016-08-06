# Running the Foxy Custom Shipping Endpoint on AWS Lambda

AWS Lambda is a low-cost compute service - that allows you to run code in response to events, but with the benefits of Amazon's scalability. For most stores, the free tier provided by Lambda would exceed your requirements, but even if not, it's incredibly cheap. As an example, your store would have to do over 1 million shipping requests in a given month before you broke through the free tier limits. On the other end of the scale, if your shipping endpoint was hit 10 million times in a month, your costs for Lambda would be around US$1.80. 

This set up also makes use of Amazon's API Gateway service which is priced based on the number of requests it receives and the size of the response it sends. If your store had 1 million shipping requests in a month, it would cost you around USD$3.55 (but would also fall under the free tier for the first 12 months). To use the same 10 million request in a month as above, the API Gateway would cost you just over $35.

### 1. Create files for upload

Create a folder and make a new file called `index.js` and paste the following:

```js
var ShippingResponse = require('foxy-shipping-response');

exports.handler = function (event, context) {
  var cart_details = event.body;
  console.log("Starting request for " + cart_details['_embedded']['fx:shipment']['postal_code'] + " " + cart_details['_embedded']['fx:shipment']['country']);
  rates = new ShippingResponse(cart_details);

  // Include custom logic here

  console.log("Finishing");
  context.succeed(rates.output(false));
};
```
[As detailed in the readme](https://github.com/Foxy/foxy-shipping-endpoint-node) - create your custom shipping rate logic and include it within the script where noted above.

When you have your logic ready, in your terminal, `cd` to that folder and run `npm install foxy-shipping-response`.

Make a zip archive of the `index.js` file and the `node_modules` folder that was just created.

### 2. Create Lambda function

1. Go to https://aws.amazon.com/, and either create a new account or login to your existing account to access the console.
1. From the console, under "Compute" select "Lambda". If you don't already have a Lambda function - you'll see a landing screen. Click the "Get Started Now" button. If you do already have functions, create a new function.
1. You'll be presented with the option to start with a blueprint - press the "Skip" button at the bottom.
1. On the following screen, you'll be able to configure your Lambda function:
  1. give your function a name (for example "foxyShippingEndpoint"), and if not already selected, chose the "Node.js 4.3" runtime.
  1. Select to "Upload a .ZIP file" and upload the archive you created earlier.
  1. Leave the "Handler" as "index.handler"
  1. Under "Role", if you have a role already you can select that, otherwise simply select the "* Basic Execution Role". This will open a new tab, leave the fields as default there and select "Allow".
  1. The remaining settings should be fine as defaults.
  1. Click "Next"
1. Review the form and then proceed.

### 3. Create an API Endpoint

At this point you've got a lambda function, but no way to connect it to Foxy. This is where Amazon's API endpoints come in:

1. From your Lambda function, select the "API endpoints" tab and click the "Add API endpoint" link.
1. In the popup, select "API Gateway" as the API endpoint type.
   1. You can leave the "API name" and "Resource name" as the default if you like, or customise them
   1. Set "Method" to "POST"
   1. Set "Security" to "Open"
   1. Press "Submit"

At this point the tab will update to show your newly created endpoint

1. From the table showing the API endpoint you just created, click the "POST" link to open that endpoint in the API endpoint management console
1. Click the panel showing the endpoint name you just created
1. Under the "Resources" column in the middle of the page, click "POST"
1. In the right hand panel that appears, click "Integration Request" and expand "Body Mapping Templates"
  1. Set "Request body passthrough" to "When there are no templates defined"
  1. Click "Add mapping template"
  1. Enter `application/json` in the text box that appears and press the tick icon to the right
  1. In the code text area that appears to the right, enter `{ "body": $input.json('$') }`
  1. Click "Save" at the bottom
1. At the top of the middle column, click the "Actions" dropdown and select "Deploy API". Select "prod" as the stage in the popup that appears.

### 4. Connect your new endpoint into Foxy

Now you've got a public API endpoint you can provide to Foxy!

1. Return to the Lambda management console, and click your function
1. Click the "API endpoints" tab and copy the "API endpoint URL" link.
1. Swith to your store's Foxy administration and go to the "Shipping" section.
1. At the bottom of the options, enable the "use custom endpoint" option and paste the URL into the text input that appears. Save the page.

### 5. Test!

At this point - everything should be connected together. If you hit your store checkout with a live shipping product, the custom rates you created in the Lambda function should be displayed as options you can select after entering a shipping address.s.