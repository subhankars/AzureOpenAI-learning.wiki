(Gen-AI generated content, Not human verified yet)

# Creating Adaptive Cards from ChatGPT Output

In this post, we'll explore how to create adaptive cards from ChatGPT output using Azure OpenAI Service and the Adaptive Cards library.

## Step 1: Generate Text Using ChatGPT

The first step in creating an adaptive card from ChatGPT output is to generate text using the ChatGPT model. This can be done using the Azure OpenAI Service, which provides a REST API for accessing OpenAI's powerful language models.

Here's an example of how you might generate text using ChatGPT in C#:

```csharp
using System;
using Azure.AI.OpenAI;
using Azure.Core;

namespace AzureOpenAIService
{
    public class OpenAIClient
    {
        private static readonly string endpoint = "https://your-resource-name.openai.azure.com";
        private static readonly string apiKey = "YOUR-API-KEY-HERE";

        public static void GenerateText(string prompt)
        {
            var credential = new AzureKeyCredential(apiKey);
            var client = new OpenAIClient(new Uri(endpoint), credential);

            var options = new CompletionsOptions(prompt)
            {
                Model = "text-davinci-002",
                MaxTokens = 150
            };

            Response<Completions> response = client.GetCompletions("myDeploymentId", options);
            string completion = response.Value.Choices[0].Text;
            Console.WriteLine(completion);
        }
    }
}
```

In this example, we’re using the Azure.AI.OpenAI namespace to create an instance of the OpenAIClient class. We’re providing the endpoint and API key for our Azure OpenAI resource as arguments to the constructor.

We’re then creating an instance of the CompletionsOptions class and setting the Model, Prompt, and MaxTokens properties to specify the parameters for our request. Finally, we’re calling the GetCompletions method on our OpenAIClient instance to generate text using ChatGPT.

Here’s an example of how you might use this code to generate text using ChatGPT:


```csharp
OpenAIClient.GenerateText("What are the friendliest cat breeds?");
```

## Step 2: Parse the ChatGPT Output

Once you have the ChatGPT output, you'll need to parse it to extract the relevant information that you want to include in the adaptive card. This could include text, links to images or videos, and other data. The specific steps for parsing the output will depend on the format and content of the output.

Here's an example that shows how you might parse a simple text output to extract links to images:

```csharp
using System.Collections.Generic;
using System.Text.RegularExpressions;

namespace AzureOpenAIService
{
    public class OpenAIClient
    {
        public static List<string> ExtractImageLinks(string text)
        {
            var imageLinks = new List<string>();
            var matches = Regex.Matches(text, @"(https?://\S+\.(?:jpg|jpeg|png|gif))");
            foreach (Match match in matches)
            {
                imageLinks.Add(match.Value);
            }
            return imageLinks;
        }
    }
}
```

In this example, we’re using the Regex class to search for URLs in the input text that end with common image file extensions (e.g., .jpg, .png). The ExtractImageLinks method returns a list of URLs that match this pattern.

Here’s an example of how you might use this code to extract links to images from a simple text output:

```csharp
string generatedText = "Here are some images of cats: https://example.com/cat1.jpg https://example.com/cat2.jpg";
List<string> imageLinks = OpenAIClient.ExtractImageLinks(generatedText);
```

## Step 3: Create an Adaptive Card

Once you have parsed the ChatGPT output and extracted the relevant information, you can use the Adaptive Cards library or another tool to create an adaptive card that includes this information. You can customize the appearance and layout of the card using the features provided by the library or tool.

Here's an example that shows how you might create an adaptive card using the Adaptive Cards library for JavaScript:

```javascript
const AdaptiveCards = require('adaptivecards');

const template = {
    "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
    "type": "AdaptiveCard",
    "version": "1.2",
    "body": [
        {
            "type": "TextBlock",
            "text": "${title}",
            "size": "Large",
            "weight": "Bolder"
        },
        {
            "type": "ImageSet",
            "imageSize": "Medium",
            "$data": "${images}",
            "images": [
                {
                    "type": "Image",
                    "url": "${$data}"
                }
            ]
        }
    ]
};

const data = {
    title: 'Images of Cats',
    images: [
        'https://example.com/cat1.jpg',
        'https://example.com/cat2.jpg'
    ]
};

const card = new AdaptiveCards.AdaptiveCard();
card.parse(template);
const renderedCard = card.render(data);
```

In this example, we're defining an adaptive card template using JSON. The template includes placeholders for dynamic data, such as `${title}` and `${images}`. We're then creating an instance of `AdaptiveCards.AdaptiveCard`, parsing the template, and rendering it with some sample data.

## Step 4: Display the Adaptive Card

Once you have created the adaptive card, you can display it in your application or send it to a user as part of a conversation. The specific steps for doing this will depend on the platform and tools you are using.

For example, if you're building a web application, you might append the rendered adaptive card to the DOM using JavaScript. If you're building a bot using the Microsoft Bot Framework, you might send the adaptive card to the user as part of a message.

## Conclusion

In this post, we've explored how to create adaptive cards from ChatGPT output using Azure OpenAI Service and the Adaptive Cards library. By following these steps, you can generate rich, interactive content that can be displayed in a card format across multiple platforms.
