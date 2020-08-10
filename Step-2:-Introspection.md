![Prisma GraphQL Playground 002](https://user-images.githubusercontent.com/5511042/89754833-da332a00-db0f-11ea-8ce9-efd4d3087c49.jpeg)

```javascript
const TARGET_INTROSPECT_URL = ''; // fill this with your own introspection url

app.post('/graphql', async (req, res) => {
    const { operationName, query } = req.body;

    const params = {
        query
    };
    
    if (operationName === 'IntrospectionQuery') {
        try {
            const { data } = await axios.get(TARGET_INTROSPECT_URL, { params });
            return res.send(data);
        } catch (error) {
            return res.send(error);
        }
    }

    res.send();
});
```