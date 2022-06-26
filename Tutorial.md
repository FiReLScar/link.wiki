# Tutorial
To use Link in your project add `-llink` to your compiler, in this case we will use `gcc`.

> main.cpp
```cpp
#include <iostream>
#include <link>

int main(int argc, char** argv) {
  Link HTTP(3000); // 3000 is the port we will use
  HTTP.Get("/", [](Request* req, Response* res) { // "Get" is our method, "/" is our path
    res->Send("Hello, World!"); // This will return HTTP/1.1 200 OK with a body saying "Hello, World!"
  });
  std::cout << "Server started on port 3000!" << std::endl;
  HTTP.Start(); // Always put the Start function at the end of your code
  return 0;
}
```

Now all we have to do is compile and run it!

```shell
g++ -c main.cpp -std=c++2a -llink -o main
```
```shell
g++ main -std=c++2a -llink -o tutorial
```
```shell
./tutorial
```