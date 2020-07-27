# C++ 11 version

```c++
#include <iostream>
#include <string>
#include <tuple>
#include <cstring>

using namespace std;

template <int IDX, int MAX, typename... Args>
struct print_tuple {
    static void print(ostream& os, const tuple<Args...>& args) {
        os << get<IDX>(args) << (IDX + 1 == MAX ? "" : ", ");
        print_tuple<IDX + 1, MAX, Args...>::print(os, args);
    }
};

template <int MAX, typename... Args>
struct print_tuple<MAX, MAX, Args...> {
    static void print(ostream&, const tuple<Args...>&) {}
};

template <typename... Args>
ostream& operator<<(ostream& os, const tuple<Args...>& args) {
    os << '(';
    print_tuple<0, sizeof...(Args), Args...>::print(os, args);
    return os << ')';
}

int main()
{
    cout << make_tuple(1, 2, 3, 4, 5, string("hello world")) << endl;
    return 0;
}
```

reference:
https://stackoverflow.com/questions/6245735/pretty-print-stdtuple