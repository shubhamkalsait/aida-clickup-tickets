### INTRO

"Hey Cloudies, welcome to another session of Technical Foundation. Today we are going to see Calling an API with requests and Reading a real API response line by line, slowly, requests.get() — making a real network call from Python, Status codes (2XX/3XX/4XX/5XX) — what they mean, and Pulling one field out of a live API response — the full request-to-answer loop demystified."

---

### Slide-by-Slide Output Format

#### Slide 1
Slide Title: Calling an API with requests  
Subtitle: Reading a real API response line by line, slowly  
Script:  
- **The Bridge from Static Data to Live Networks:**
  - In earlier sessions, we practiced reading static JSON text stored on a local computer. Today, we step into the live cloud where data changes by the second.
  - When your Python program communicates with an external web service across the internet, the server transmits back an **HTTP Response payload**.
  - Before writing code to pull data, you must master the mental model of reading live, real-world API responses slowly and methodically.
- **The Anatomy of a Live JSON Response:**
  - Professional APIs rarely return raw unformatted numbers. They package information inside an envelope containing **Metadata** and **Payload**:
    - **Metadata:** Request status, timestamps, pagination info, rate limits (`status`, `timestamp`, `page`).
    - **Payload:** The actual records you requested (`results`, `users`, `servers`, `weather`).
- **Code Demonstration:**
  - ```json
    {
      "status": "success",
      "timestamp": "2026-11-30T08:00:00Z",
      "pagination": {
        "page": 1,
        "per_page": 2,
        "total_results": 42
      },
      "results": [
        {"city": "Tokyo", "temp_c": 14.5, "condition": "Clear"},
        {"city": "London", "temp_c": 7.2, "condition": "Rain"}
      ]
    }
    ```
Visuals: A postal delivery envelope metaphor: An outer postal envelope labeled "HTTP Response Envelope" holding official postage stamps labeled `status: "success"` and `timestamp`, containing an inner data letter labeled `"results"` holding organized temperature data cards for Tokyo and London.

---

#### Slide 2
Slide Title: Calling an API with requests  
Subtitle: Reading a real API response line by line, slowly  
Script:  
- **The Top-Down Lineage Dissection Strategy:**
  - When calling APIs like GitHub, AWS CloudWatch, or OpenWeather, the response can span 50 to 100 lines.
  - Never try to read every single line at once. Follow this systematic 3-step dissection sequence:
- **1. Check the Envelope Header:**
  - Inspect the top-level keys to confirm the request succeeded (`"status": "success"` or `"code": 200`).
- **2. Locate the Target Collection Container:**
  - Find the primary plural key (`"results"`, `"items"`, `"servers"`). Notice the square bracket `[` indicating an Array of records.
- **3. Inspect a Single Record Blueprint:**
  - Look inside `results[0]` to observe the exact field names and types (`"city": str`, `"temp_c": float`).
- **Code Demonstration:**
  - ```python
    sample_response = {
        "status": "success",
        "results": [
            {"city": "Tokyo", "temp_c": 14.5, "condition": "Clear"}
        ]
    }

    # Step 1: Validate top-level status
    if sample_response.get("status") == "success":
        # Step 2: Extract list container
        cities = sample_response.get("results", [])
        # Step 3: Inspect the first record's schema
        first_city = cities[0]
        print(f"Inspected City: {first_city['city']} | Temp: {first_city['temp_c']}°C")
    ```
Visuals: A magnifying glass inspecting a JSON tree: The lens focuses sequentially on `[1] Status Flag` (Green checkmark) $\rightarrow$ `[2] "results" Container` (Array bracket) $\rightarrow$ `[3] Single Item Record` (Field labels), demonstrating systematic visual decomposition.

---

#### Slide 3
Slide Title: Calling an API with requests  
Subtitle: requests.get() — making a real network call from Python  
Script:  
- **Python's Digital Courier: The `requests` Library:**
  - How does Python actually reach across the global internet to fetch data from a server in California or Dublin?
  - Web browsers like Chrome use HTTP to retrieve web pages. In Python, the industry-standard tool for HTTP communication is the **`requests` library** ("HTTP for Humans").
  - Think of `requests` as a **digital courier**: you hand it a target web URL, it travels across the internet, knocks on the remote server's door, and brings back the server's reply.
- **Making Your First Network Call: `requests.get()`:**
  - The HTTP **GET** method is the universal web verb for asking a server: *"Please send me a copy of this resource."*
  - Calling `requests.get(url)` returns a rich **`Response` object** containing everything the server sent back.
- **Code Demonstration:**
  - ```python
    import requests

    # Target URL: GitHub's public API endpoint
    url = "https://api.github.com"

    # Dispatch the courier across the internet!
    response = requests.get(url)

    # Inspect the returned response object
    print(f"Response Object: {response}")                   # Output: <Response [200]>
    print(f"Raw Text Content Type: {type(response.text)}")  # Output: <class 'str'>
    ```
Visuals: A digital courier diagram: A Python terminal on a laptop sends a messenger labeled `requests.get(url)` zooming across the internet cloud to a GitHub server rack. The server hands back a sealed data package labeled `<Response [200]>`, which the courier brings back to the Python script.

---

#### Slide 4
Slide Title: Calling an API with requests  
Subtitle: requests.get() — making a real network call from Python  
Script:  
- **The Core Attributes of a `Response` Object:**
  - When `requests.get()` completes, the returned `Response` object gives you three primary ways to inspect the data:
- **1. `response.status_code`:**
  - The 3-digit numeric report card from the server (e.g., `200` for OK, `404` for Not Found).
- **2. `response.text`:**
  - The raw, unparsed response body as a giant plain-text Python string.
- **3. `response.json()` (The Golden Shortcut):**
  - Instead of manually importing the `json` module and running `json.loads(response.text)`, `requests` provides a built-in shortcut: **`response.json()`**!
  - It automatically parses the JSON wire text and delivers a live Python dictionary or list in a single clean step.
- **Code Implementation:**
  - ```python
    import requests

    response = requests.get("https://api.github.com/users/octocat")

    # 1. Numeric status check
    print(f"Status Code: {response.status_code}")  # 200

    # 2. Automatically parse JSON wire text into a Python Dict:
    user_data = response.json()  # Converts string -> dict automatically!

    print(f"Username: {user_data['login']}")
    print(f"Bio: {user_data['bio']}")
    print(f"Public Repositories: {user_data['public_repos']}")
    ```
Visuals: A 3-prong breakdown diagram of the `Response` object: The central `<Response>` capsule branches into three meters: Meter 1 (`.status_code` $\rightarrow$ `200`), Meter 2 (`.text` $\rightarrow$ Raw string preview), Meter 3 (`.json()` $\rightarrow$ A clean Python dictionary box with usable `{key: value}` pairs).

---

#### Slide 5
Slide Title: Calling an API with requests  
Subtitle: Status codes (2XX/3XX/4XX/5XX) — what they mean  
Script:  
- **HTTP Status Codes: The Server's 3-Digit Report Card:**
  - Whenever a web server responds to your request, it includes a 3-digit **HTTP Status Code**.
  - Think of status codes as universal traffic lights informing your code whether the request succeeded, failed, or was rejected.
- **The 4 Major Status Code Families:**
  - **`2XX` — Success (Green Light):**
    - The request was received, understood, and accepted.
    - *Common:* `200 OK` (Standard success), `201 Created` (New resource created).
  - **`3XX` — Redirection (Detour):**
    - Further action needed. The resource has moved to a different URL.
    - *Common:* `301 Moved Permanently`.
  - **`4XX` — Client Error (Your Mistake / Yellow Light):**
    - The client sent an invalid request or lacked authorization.
    - *Common:* `400 Bad Request`, `401 Unauthorized` (Missing API key), `403 Forbidden` (Insufficient permissions), `404 Not Found` (URL does not exist).
  - **`5XX` — Server Error (Their Mistake / Red Alert):**
    - The remote server crashed internally or timed out.
    - *Common:* `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`.
Visuals: A 4-tier traffic light infographic: Tier 1 (Green Badge: `2XX Success` - "Everything worked"), Tier 2 (Blue Badge: `3XX Redirection` - "Detour / Moved"), Tier 3 (Yellow Badge: `4XX Client Error` - "You made a mistake: 401/403/404"), Tier 4 (Red Siren: `5XX Server Error` - "Server crashed: 500/503").

---

#### Slide 6
Slide Title: Calling an API with requests  
Subtitle: Status codes (2XX/3XX/4XX/5XX) — what they mean  
Script:  
- **Defensive Error Handling: `raise_for_status()`:**
  - A major beginner misconception: *"If `requests.get()` didn't throw an error, my request worked!"*
  - If you query a nonexistent endpoint, `requests.get()` successfully downloads the `404 Not Found` error page! If you try calling `.json()` on that HTML error page, your program crashes with a `JSONDecodeError`.
- **The Professional Defense: `response.raise_for_status()`:**
  - Calling `response.raise_for_status()` checks the status code automatically.
  - If the code is `200`, nothing happens and execution continues smoothly.
  - If the code is in the `4XX` or `5XX` family, it immediately raises an **`HTTPError`** exception that you can catch in a `try/except` block!
- **Code Implementation:**
  - ```python
    import requests

    def check_service_health(endpoint_url):
        try:
            response = requests.get(endpoint_url, timeout=5)
            response.raise_for_status()  # Throws HTTPError if 4XX or 5XX!
            return response.json()
        except requests.exceptions.HTTPError as http_err:
            print(f"[STATUS ALERT] Server returned error code: {response.status_code}")
        except requests.exceptions.RequestException as net_err:
            print(f"[NETWORK ALERT] Could not reach server: {net_err}")
        return None

    # Test against an invalid URL:
    check_service_health("https://api.github.com/nonexistent_route_404")
    ```
Visuals: An automated inspection gate: A response packet labeled `Status: 404` passes through `response.raise_for_status()`. A tripwire activates an immediate exception catch into an amber alert block labeled `except HTTPError`, preventing invalid HTML error pages from poisoning downstream data processing.

---

#### Slide 7
Slide Title: Calling an API with requests  
Subtitle: Pulling one field out of a live API response — the full request-to-answer loop demystified  
Script:  
- **The Complete Request-to-Answer Pipeline:**
  - Let's connect all concepts into one unified, end-to-end production workflow:
    1. **Request:** Issue `requests.get(url)`.
    2. **Verify:** Confirm `response.status_code == 200` or call `raise_for_status()`.
    3. **Parse:** Deserialize the wire JSON text into Python structures with `response.json()`.
    4. **Extract:** Traverse the nested dictionary keys to extract the specific target field.
    5. **Format:** Present the final clean answer to the user or save it to disk.
- **Live Code Demonstration (Open-Meteo Weather API):**
  - ```python
    import requests

    # Live public weather endpoint for Tokyo (No API key required)
    url = "https://api.open-meteo.com/v1/forecast?latitude=35.68&longitude=139.76&current_weather=true"

    response = requests.get(url, timeout=10)

    if response.status_code == 200:
        data = response.json()

        # Step 4: Extracting ONE specific nested field
        current_temp = data["current_weather"]["temperature"]
        wind_speed = data["current_weather"]["windspeed"]

        # Step 5: Format the answer
        print(f"Live Weather in Tokyo -> Temperature: {current_temp}°C | Wind: {wind_speed} km/h")
    else:
        print(f"API query failed with status: {response.status_code}")
    ```
Visuals: A 5-step circular lifecycle diagram: `1. requests.get()` $\rightarrow$ `2. Status 200 Verified` $\rightarrow$ `3. response.json()` $\rightarrow$ `4. Key Extraction (['current_weather']['temperature'])` $\rightarrow$ `5. Clean User Presentation ("14.5°C")`.

---

#### Slide 8
Slide Title: Calling an API with requests  
Subtitle: Pulling one field out of a live API response — the full request-to-answer loop demystified  
Script:  
- **Production Golden Rules for Cloud API Integrations:**
  - When writing cloud scripts or DevOps automation tools that interact with APIs, follow these three non-negotiable rules:
- **1. Always Set a `timeout`:**
  - By default, `requests.get()` has **no timeout**. If a remote server hangs or drops packets, your Python script will freeze forever! Always specify `timeout=10` (10 seconds).
- **2. Use the `params={}` Parameter for Query Strings:**
  - Never concatenate query parameters manually with strings (`url + "?q=" + query`).
  - Pass a clean dictionary to `params={}`: `requests` will safely URL-encode spaces, special characters, and parameters automatically.
- **3. Defensive Extraction with `.get()`:**
  - Guard your extractions against unexpected schema changes so a missing field doesn't crash your entire automation.
- **Code Implementation:**
  - ```python
    import requests

    api_endpoint = "https://api.github.com/search/repositories"
    query_params = {"q": "language:python", "sort": "stars", "order": "desc"}

    try:
        response = requests.get(api_endpoint, params=query_params, timeout=5)
        response.raise_for_status()
        payload = response.json()

        # Defensively pull top repository's star count
        top_repo = payload.get("items", [])[0]
        repo_name = top_repo.get("full_name", "Unknown")
        stars = top_repo.get("stargazers_count", 0)

        print(f"Top Python Repository: {repo_name} (⭐ {stars:,} stars)")
    except requests.exceptions.RequestException as err:
        print(f"Cloud API Query Failed: {err}")
    ```
Visuals: A production readiness badge card with 3 golden seals: Seal 1 (`timeout=5` - Prevents Frozen Hangs), Seal 2 (`params={}` - Safe Parameter Encoding), Seal 3 (Defensive `.get()` Extraction - Bulletproof Schema Resilience).

---

### Outro

"And that is the complete picture of calling APIs with the requests library, understanding HTTP status codes, and extracting live data in Python!

Today, we demystified:
- How to slowly read and dissect real API payloads, separating outer metadata envelopes from inner target collections.
- Making live network calls across the internet using requests.get() and converting payloads instantly with response.json().
- The universal language of HTTP status codes across the 2XX (Success), 3XX (Redirect), 4XX (Client Error), and 5XX (Server Error) families.
- Defensive API engineering using response.raise_for_status() to intercept network failures before they corrupt your code.
- And the complete request-to-answer pipeline, extracting single live data fields safely with timeouts and query parameters.

With the power to communicate with live web services, your Python scripts are no longer isolated programs—they can now ingest real-time data, control remote cloud infrastructure, and connect to any service on the internet!

Thank you so much for learning with us today.

Keep learning, keep experimenting, and keep building. See you in the next session, Cloudies!"
