(Gen-AI generated content, Not human verified yet)

# Creating Adaptive Cards from ChatGPT Output

In this post, we'll explore how to create adaptive cards from ChatGPT output using Azure OpenAI Service and the Adaptive Cards library.

## Step 1: Generate Text Using ChatGPT

The first step in creating an adaptive card from ChatGPT output is to generate text using the ChatGPT model. This can be done using the Azure OpenAI Service, which provides a REST API for accessing OpenAI's powerful language models.

Here's an example of how you might generate text using ChatGPT in C#:

```csharp
using System;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json.Linq;

namespace AzureOpenAIService
{
    public class OpenAIClient
    {
        private static readonly HttpClient client = new HttpClient();
        private static readonly string endpoint = "https://api.openai.com/v1/engines/davinci/completions";
        private static readonly string apiKey = "YOUR-API-KEY-HERE";

        public static async Task<string> GenerateTextAsync(string prompt)
        {
            client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", apiKey);

            var requestBody = new JObject();
            requestBody["prompt"] = prompt;
            requestBody["max_tokens"] = 150;

            var response = await client.PostAsync(endpoint, new StringContent(requestBody.ToString(), Encoding.UTF8, "application/json"));
            var responseBody = await response.Content.ReadAsStringAsync();
            var responseJson = JObject.Parse(responseBody);

            return responseJson["choices"]?[0]?["text"]?.ToString();
        }
    }
}
```

In this example, we're using the `HttpClient` class to send a POST request to the Azure OpenAI Service API. We're specifying the `prompt` parameter to provide input for the model, and we're setting the `max_tokens` parameter to specify the maximum number of tokens to generate in the response.

Here's an example of how you might use this code to generate text using ChatGPT:

```csharp
string generatedText = await OpenAIClient.GenerateTextAsync("What is the capital of France?");
```

## Step 2: Parse the ChatGPT Output

Once you have the ChatGPT output, you'll need to parse it to extract the relevant information that you want to include in the adaptive card. This could include text, links to images or videos, and other data. The specific steps for parsing the output will depend on the format and content of the output.

Here's an example that shows how you might parse a simple text output to extract links to images:

```python
import re

def extract_image_links(text):
    image_links = re.findall(r'(https?://\S+\.(?:jpg|jpeg|png|gif))', text)
    return image_links

generated_text = "Here are some images of cats: https://example.com/cat1.jpg https://example.com/cat2.jpg"
image_links = extract_image_links(generated_text)
```

In this example, we're using a regular expression to search for URLs in the generated text that end with common image file extensions (e.g., `.jpg`, `.png`). The `extract_image_links` function returns a list of URLs that match this pattern.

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
