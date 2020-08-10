![Prisma GraphQL Playground 003](https://user-images.githubusercontent.com/5511042/89754837-db645700-db0f-11ea-888e-25be51b73068.jpeg)

```javascript
const TARGET_INTROSPECT_URL = ''; // fill this yourself
const TARGET_QUERY_URL = ''; // fill this yourself

app.post('/graphql', async (req, res) => {
    const { operationName, query, variables } = req.body;

    const params = {
        query,
        variables
    };
    
    if (operationName === 'IntrospectionQuery') {
        try {
            const { data } = await axios.get(TARGET_INTROSPECT_URL, { params });
            return res.send(data);
        } catch (error) {
            return res.send(error);
        }
    }

    try {
        const { data } = await axios.get(TARGET_QUERY_URL, { params });
        res.send(data);
    } catch (error) {
        res.send(error);
    }
});
```