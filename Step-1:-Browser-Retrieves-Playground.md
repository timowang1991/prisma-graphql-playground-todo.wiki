![Prisma GraphQL Playground 001](https://user-images.githubusercontent.com/5511042/89754828-d4d5df80-db0f-11ea-87ff-ec1aa44781b5.jpeg)

```javascript
app.get('/playground', expressPlayground({
    endpoint: '/graphql'
}));
```