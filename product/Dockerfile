FROM node:18-alpine
WORKDIR /app
RUN echo '{"name":"techmart-product","version":"1.0.0"}' > package.json
EXPOSE 8080
CMD ["node", "-e", "require('http').createServer((req,res)=>res.end('TechMart Product Service')).listen(8080)"]
