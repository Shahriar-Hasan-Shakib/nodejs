# Serverless Node.js
> AWS Lambda, Azure Functions, এবং serverless patterns

## সূচিপত্র
- [Serverless Architecture](#architecture)
- [AWS Lambda](#aws-lambda)
- [Azure Functions](#azure-functions)
- [Serverless Framework](#serverless-framework)
- [Best Practices](#best-practices)

---

## Architecture

**Serverless সুবিধা:**
- No server management
- Auto-scaling
- Pay per execution
- Event-driven
- Fast deployment

---

## AWS Lambda

```javascript
// handler.js
export const handler = async (event, context) => {
  console.log('Event:', JSON.stringify(event));
  
  const { httpMethod, body } = event;
  
  if (httpMethod === 'POST') {
    const data = JSON.parse(body);
    // Process data
    
    return {
      statusCode: 200,
      body: JSON.stringify({ message: 'Success', data })
    };
  }
  
  return {
    statusCode: 404,
    body: JSON.stringify({ error: 'Not found' })
  };
};
```

---

## Azure Functions

```javascript
// index.js
export default async function (context, req) {
  context.log('HTTP trigger function processed a request.');
  
  const name = req.query.name || req.body?.name;
  
  context.res = {
    status: 200,
    body: { message: `Hello, ${name}!` }
  };
}
```

---

## Serverless Framework

```yaml
# serverless.yml
service: myapp

provider:
  name: aws
  runtime: nodejs20.x
  region: us-east-1

functions:
  api:
    handler: handler.main
    events:
      - http:
          path: /{proxy+}
          method: ANY
  
  scheduled:
    handler: handler.cron
    events:
      - schedule: rate(1 hour)
```

```bash
# Deploy
serverless deploy

# Invoke function
serverless invoke -f api --data '{"name":"John"}'

# View logs
serverless logs -f api --tail
```

---

## Best Practices

✅ Keep functions small and focused
✅ Use environment variables
✅ Implement cold start optimization
✅ Use connection pooling for databases
✅ Monitor execution time and costs

---

**পরবর্তী**: [CLI Applications](./63-cli-applications.md)
