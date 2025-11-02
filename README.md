# level3-task6
#include <iostream>
using namespace std;

int main() {
    int n, cem = 0;

    cout << "Ededi daxil edin: ";
    cin >> n;

    if (n < 1) {
        cout << "Zehmet olmasa 1-den boyuk eded daxil edin." << endl;
    } else {
        for (int i = 1; i <= n; i++) {
            cem += i;
        }
        cout << "1-den " << n << "-e qeder ededlerin cemi: " << cem << endl;
    }

    return 0;
}
