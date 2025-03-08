Test Cases to Automate

The test cases to cover more scenarios, including edge cases, negative testing, and validation of response data. Below is a **comprehensive list of test cases** for API automation testing, along with Python examples for each.

---

### **Comprehensive Test Cases for API Automation**

#### **1. GET /posts**
1. Verify the status code is `200`.
2. Verify the response is a non-empty list.
3. Verify each post has the required fields: `userId`, `id`, `title`, `body`.
4. Verify the number of posts returned (e.g., 100 posts).
5. Verify the response time is within an acceptable limit (e.g., < 1 second).
6. Verify the `Content-Type` header is `application/json`.

#### **2. GET /posts/{id}**
1. Verify the status code is `200` for a valid post ID.
2. Verify the response contains the correct post ID.
3. Verify the structure of the post (e.g., `userId`, `id`, `title`, `body`).
4. Test with an invalid post ID (e.g., `9999`) and verify the status code is `404`.
5. Test with a non-numeric post ID (e.g., `abc`) and verify the status code is `404`.
6. Verify the response time is within an acceptable limit.

#### **3. POST /posts**
1. Verify the status code is `201` for a successful creation.
2. Verify the response contains the created post data.
3. Verify the request payload matches the response.
4. Test with an incomplete payload (e.g., missing `title`) and verify the status code is `400`.
5. Test with an invalid payload (e.g., extra fields) and verify the status code is `400`.
6. Test with an empty payload and verify the status code is `400`.
7. Verify the `Content-Type` header is `application/json`.

#### **4. PUT /posts/{id}**
1. Verify the status code is `200` for a successful update.
2. Verify the response contains the updated post data.
3. Verify the request payload matches the response.
4. Test with an invalid post ID and verify the status code is `404`.
5. Test with an incomplete payload (e.g., missing `body`) and verify the status code is `400`.
6. Test with an empty payload and verify the status code is `400`.
7. Verify the `Content-Type` header is `application/json`.

#### **5. DELETE /posts/{id}**
1. Verify the status code is `200` for a successful deletion.
2. Verify the response is empty.
3. Test with an invalid post ID and verify the status code is `404`.
4. Verify the `Content-Type` header is `application/json`.

#### **6. Edge Cases**
1. Test with a very large post ID (e.g., `999999999`) and verify the status code is `404`.
2. Test with a very large payload (e.g., 10,000 characters) and verify the API handles it gracefully.
3. Test with special characters in the payload (e.g., `title: "!@#$%^&*()"`) and verify the response.
4. Test with a very high `userId` (e.g., `999999`) and verify the response.

#### **7. Performance Testing**
1. Verify the response time for `GET /posts` is within an acceptable limit (e.g., < 1 second).
2. Verify the response time for `POST /posts` is within an acceptable limit.
3. Test the API under load (e.g., 100 requests in parallel) and verify it handles the load gracefully.

#### **8. Security Testing**
1. Test with unauthorized access (e.g., without authentication) and verify the status code is `401`.
2. Test with invalid headers (e.g., missing `Content-Type`) and verify the status code is `400`.
3. Test with SQL injection payload (e.g., `title: "'; DROP TABLE posts; --"`) and verify the API is secure.

---

### **Python Code for Expanded Test Cases**

Here’s how you can implement some of these test cases in Python using `pytest` and `requests`:

```python
import requests
import time

# Base URL
BASE_URL = "https://jsonplaceholder.typicode.com"

# Test GET /posts
def test_get_all_posts():
    start_time = time.time()
    response = requests.get(f"{BASE_URL}/posts")
    end_time = time.time()

    assert response.status_code == 200
    assert isinstance(response.json(), list)
    assert len(response.json()) == 100  # Verify number of posts
    assert end_time - start_time < 1  # Verify response time
    assert response.headers["Content-Type"] == "application/json; charset=utf-8"

# Test GET /posts/{id} with invalid ID
def test_get_single_post_invalid_id():
    response = requests.get(f"{BASE_URL}/posts/9999")
    assert response.status_code == 404

# Test POST /posts with incomplete payload
def test_create_post_incomplete_payload():
    payload = {
        "title": "foo",
        "userId": 1
    }
    response = requests.post(f"{BASE_URL}/posts", json=payload)
    assert response.status_code == 400

# Test PUT /posts/{id} with invalid ID
def test_update_post_invalid_id():
    payload = {
        "title": "updated title",
        "body": "updated body",
        "userId": 1
    }
    response = requests.put(f"{BASE_URL}/posts/9999", json=payload)
    assert response.status_code == 404

# Test DELETE /posts/{id} with invalid ID
def test_delete_post_invalid_id():
    response = requests.delete(f"{BASE_URL}/posts/9999")
    assert response.status_code == 404

# Test POST /posts with special characters
def test_create_post_special_characters():
    payload = {
        "title": "!@#$%^&*()",
        "body": "special characters",
        "userId": 1
    }
    response = requests.post(f"{BASE_URL}/posts", json=payload)
    assert response.status_code == 201
    assert response.json()["title"] == payload["title"]

# Test GET /posts/{id} with non-numeric ID
def test_get_single_post_non_numeric_id():
    response = requests.get(f"{BASE_URL}/posts/abc")
    assert response.status_code == 404

# Test POST /posts with large payload
def test_create_post_large_payload():
    payload = {
        "title": "A" * 10000,  # 10,000 characters
        "body": "large payload",
        "userId": 1
    }
    response = requests.post(f"{BASE_URL}/posts", json=payload)
    assert response.status_code == 201
    assert response.json()["title"] == payload["title"]
```

---

### **Running the Tests**
1. Save the above code in a file, e.g., `test_api_expanded.py`.
2. Run the tests using `pytest`:
   ```bash
   pytest test_api_expanded.py -v
   ```

---

### **Next Steps**
- Use a testing framework like `pytest` or `unittest` for better test organization.
- Integrate with tools like `Allure` or `pytest-html` for reporting.
- Use libraries like `requests-mock` for mocking API responses in unit tests.
- Explore performance testing tools like `locust` or `JMeter` for load testing.

