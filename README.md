# AWS Lambda "Hello, World!" Function

This simple AWS Lambda function demonstrates how to create a minimal serverless application in Python that returns a greeting message.  
It can respond with a personalized greeting when you pass a `name` key in the event input.

---

## Function Code

```python
def lambda_handler(event, context):
    """Simple AWS Lambda that returns a greeting message."""

    # You can pass a 'name' key via the test event
    name = event.get('name', 'World')

    message = f"Hello, {name}! This is AWS Lambda running in Python."

    return {
        'statusCode': 200,
        'body': message
    }
````

---

## How It Works

1. AWS Lambda invokes the `lambda_handler` function whenever the Lambda function is triggered.
2. The `event` parameter carries input data (for example, from an API Gateway request).
3. The code checks if a `name` key exists in the `event`.

   * If yes → it says hello to that name.
   * If not → it defaults to `"World"`.
4. The function returns an HTTP-style JSON response with:

   * `statusCode`: HTTP 200 (OK)
   * `body`: Greeting message text

---

## Example Test Events

### Input with name

```json
{
  "name": "Ikhsan"
}
```

**Output**

```json
{
  "statusCode": 200,
  "body": "Hello, Ikhsan! This is AWS Lambda running in Python."
}
```

### Input without name

```json
{}
```

**Output**

```json
{
  "statusCode": 200,
  "body": "Hello, World! This is AWS Lambda running in Python."
}
```

---

## How to Deploy

### Option 1: AWS Management Console

1. Open **AWS Lambda Console**.
2. Click **Create function** → Choose **Author from scratch**.
3. Set:

   * **Function name:** `hello-world-lambda`
   * **Runtime:** `Python 3.x`
4. Paste the function code into the inline editor.
5. Click **Deploy**.
6. Test it using the sample events above.

### Option 2: AWS CLI

Save your function in a file named `lambda_function.py`, then run:

```bash
zip function.zip lambda_function.py

aws lambda create-function \
  --function-name hello-world-lambda \
  --runtime python3.12 \
  --role arn:aws:iam::<YOUR_ACCOUNT_ID>:role/<YOUR_LAMBDA_ROLE> \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip
```

---

## Notes

* This example demonstrates the basic structure of a Lambda function in Python.
* You can extend it to connect with API Gateway, DynamoDB, S3, or other AWS services.
* Ideal for beginners learning serverless architecture and AWS Lambda fundamentals.

---

**Author:** Mohamad Ikhsan Nurulloh
**License:** MIT
