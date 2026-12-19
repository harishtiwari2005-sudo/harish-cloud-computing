# IBM Cloud Internship: Learning Journal

**Intern:** Harish Tiwari
**Focus:** IBM Cloud (Watson AI services and Cloudant NoSQL database)

This repository documents what I have learned so far during my IBM Cloud internship. Each day covers the service I worked with, how I used it, and the commands or data involved.

\---

## Table of Contents

* [Day 1: Watson Speech to Text and Text to Speech](#day-1-watson-speech-to-text-and-text-to-speech)

  * [1. Speech to Text](#1-speech-to-text)
  * [2. Text to Speech](#2-text-to-speech)
* [Day 2: IBM Cloudant](#day-2-ibm-cloudant)

  * [How to Create a Cloudant Instance](#how-to-create-a-cloudant-instance)
  * [How to Create a Database and Document](#how-to-create-a-database-and-document)
* [Key Takeaways](#key-takeaways)
* [Security Notes](#security-notes)

\---

## Day 1: Watson Speech to Text and Text to Speech

On Day 1 I provisioned two IBM Watson services on IBM Cloud (region: **Sydney, `au-syd`**) and called their REST APIs using `curl`.

Both services are authenticated with an **API key** and a service **URL**, which are available on the service's *Getting Started* page in the IBM Cloud dashboard.

### 1\. Speech to Text

Converts spoken audio into written text.

**What I did:** Sent a FLAC audio file to the `/v1/recognize` endpoint and received a JSON transcript in response.

```bash
curl -X POST -u "apikey:{apikey}" \\
--header "Content-Type: audio/flac" \\
--data-binary @{path\_to\_file}audio-file.flac \\
"{url}/v1/recognize"
```

|Part|Meaning|
|-|-|
|`-X POST`|Sends an HTTP POST request|
|`-u "apikey:{apikey}"`|Basic authentication using the literal username `apikey` and my service API key as the password|
|`--header "Content-Type: audio/flac"`|Tells the service what audio format is being sent|
|`--data-binary @{path\_to\_file}audio-file.flac`|Uploads the audio file as raw binary data|
|`{url}/v1/recognize`|The Speech to Text recognition endpoint|

**Output:** A JSON response containing the transcript and a confidence score for each recognized segment.

### 2\. Text to Speech

Converts written text into natural-sounding audio.

**What I did:** Sent a text string to the `/v1/synthesize` endpoint and saved the generated audio as a WAV file.

```bash
curl -X POST -u "apikey:{apikey}" \\
--header "Content-Type: application/json" \\
--header "Accept: audio/wav" \\
--data "{\\"text\\":\\"hello world\\"}" \\
--output hello\_world.wav \\
"{url}/v1/synthesize?voice=en-US\_MichaelV3Voice"
```

|Part|Meaning|
|-|-|
|`Content-Type: application/json`|The request body is JSON|
|`Accept: audio/wav`|Requests the response as a WAV audio file|
|`--data "{\\"text\\":\\"hello world\\"}"`|The text to be spoken|
|`--output hello\_world.wav`|Saves the audio response to a local file|
|`?voice=en-US\_MichaelV3Voice`|Selects the US English male voice "Michael" (V3)|

**Output:** A file named `hello\_world.wav` that speaks "hello world".

\---

## Day 2: IBM Cloudant

IBM Cloudant is a fully managed **NoSQL document database** on IBM Cloud. It stores data as **JSON documents** and is accessible over an HTTP API, which makes it a good fit for web and mobile applications.

**What I did:** Created a Cloudant instance, created a database, and added a JSON document containing my own profile information.

### How to Create a Cloudant Instance

1. **Log in** to the [IBM Cloud console](https://cloud.ibm.com).
2. Click **Catalog** in the top navigation bar.
3. In the search box, type **Cloudant** and select the **Cloudant** service from the results.
4. On the service creation page, configure the instance:

   * **Region:** Choose the location closest to you (I used Sydney, `au-syd`, to match my other services).
   * **Plan:** Select a plan. The free **Lite** plan, where available, is enough for learning and testing.
   * **Instance name:** Give it a meaningful name, for example `cloudant-internship`.
   * **Authentication method:** Choose **IAM** (recommended) or **IAM and legacy credentials**.
5. Review the summary and click **Create**.
6. Wait for the instance to be provisioned. It will then appear in your **Resource list** under *Databases*.
7. Open the instance and go to **Service credentials** to create credentials (API key and URL) if you want to connect to it from code or `curl`.
8. Click **Launch Dashboard** to open the Cloudant dashboard, where you manage databases and documents.

### How to Create a Database and Document

1. In the Cloudant dashboard, open the **Databases** tab.
2. Click **Create Database** (top right).
3. Enter a database name (lowercase letters, digits, and some symbols such as `\_` and `-` are allowed, and it must start with a letter), choose **Non-partitioned**, and click **Create**.
4. Open the new database and click **Create Document** (or the **+** button next to *All Documents*).
5. Replace the default content with your JSON document, then click **Create Document** to save it.
6. The document now appears in the **All Documents** list, and Cloudant adds the `\_id` and `\_rev` fields automatically.

### Document created

```json
{

&#x20; "\_id": "1f1b6539702cf26e90fd8adf0bdce197",

&#x20; "\_rev": "2-bfd5d9f4f5eadbb55545279fa127062d",

&#x20; "id": "harish001",

&#x20; "name": "Harish\_Tiwari",

&#x20; "department": "b\_tech\_cse",

&#x20; "email": "harishtiwari2005@gmail.com",

&#x20; "subject": "dbms",

&#x20; "location": "prayagraj",

&#x20; "lecture\_response": "good",

&#x20; "lab\_response": "Excellent"

}
```

### Concepts shown in this document

|Concept|Example in the document|
|-|-|
|String values|`"name"`, `"email"`, `"subject"`|
|Boolean value|`"isActive": true`|
|Array|`"skills": \["Java", "Spring Boot", "React"]`|
|Nested object|`"address": { "city": ..., "country": ... }`|

Unlike a relational (SQL) database, Cloudant does not require a fixed schema. Each document can have its own structure, and nested data such as `address` and `skills` can be stored directly inside one document rather than in separate tables.

> \*\*Note:\*\* Cloudant automatically adds `\_id` and `\_rev` fields to documents. `\_id` uniquely identifies a document, and `\_rev` tracks its revision history.

\---

## Key Takeaways

* IBM Cloud services are consumed through **REST APIs**, so they can be tested with simple `curl` commands.
* **Speech to Text** and **Text to Speech** are Watson AI services that convert between audio and text.
* Authentication uses an **API key** plus a **service URL** specific to each service instance and region.
* **Cloudant** stores flexible JSON documents, supporting nested objects and arrays without a fixed schema.

\---

## Security Notes

* Replace `{apikey}`, `{url}`, and `{path\_to\_file}` with your own values when running the commands. The placeholders above are intentionally left unfilled.
* **Never commit real API keys to GitHub or share them publicly.** If a key is ever exposed, regenerate it from the IBM Cloud dashboard.

\---

## Next Steps

*(This section will be updated as the internship continues.)*

