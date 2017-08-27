## **Performance Analysis on GoLang concurrenty using MessageBoard application:**

Performance Test with a typical implementation for HTTP REST API processing using GoLang

**REST Client Configuration:**
![](https://github.com/krkartick/MessageBoardServer/blob/master/RESTClientConfiguration.png)

Performance on MessageBoardv1 with one native HTTP client support in GoLang:

Performance Graph:  HTTP REST Method: POST No. of Requests: 1000 Time taken: 12955 ms
![](https://github.com/krkartick/MessageBoardServer/blob/master/GoLangNativeHttpPerformance.png)

Performance on MessageBoardv2 with concurrency support for GoLang:

Performance Report: HTTP REST Method: POST No. of Requests: 1000 Time taken: 6293 ms
![](https://github.com/krkartick/MessageBoardServer/blob/master/GoLangConcurrentHttpPerformance.png)
