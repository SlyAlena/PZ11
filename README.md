# PZ11
![Alt text](URL_to_image "Optional title")
<img width="1293" height="672" alt="Снимок экрана (29)" src="https://github.com/user-attachments/assets/3c2ea9fb-fe9b-4dea-9d4c-c7d2d374d159" />

Задание 1

    #include <iostream>
    using namespace std;

    int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;

    // Ваш код:
    int i = 1;
    while(i <= n) {
        cout << i << ' ';
        i++;
    }


    return 0;
    }

Задание 2

     #include <iostream>
      using namespace std;

      int main() {
      setlocale(LC_ALL, "Russian");

      int n;
      cin >> n;

      // Ваш код:
      int sum = 0;
      int i = 1;
  
       while(i <= n) {
       sum += i++;
      
       }
      cout << sum;



      return 0;
      }

Задание 3

    #include <iostream>
    using namespace std;

    int main() {
    setlocale(LC_ALL, "Russian");

    // Ваш код:
    int n, sum = 0;
    cin >> n;
    while(n != 0) {
        sum += n;
        cin >> n;
    }
    cout << sum;


    return 0;
    }



    return 0;
    }

Задание 4

    #include <iostream>
    using namespace std;

    int main() {
    setlocale(LC_ALL, "Russian");
    int n;
    cin >> n;

    // Ваш код:
    int i = 1;
    while(i <= n) {
        if(i % 2 == 0) {
        cout << i << ' ';
        }
        i++;
    }

    


    return 0;
    }
   
Задание 5

    #include <iostream>
    using namespace std;

    int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;

    // Ваш код:
    int factorial = 1;
    int i = 1;
    while(i <= n) {
        factorial *= i;
        i++;
    }
    cout << factorial;


    return 0;
    }

Задание 6

    #include <iostream>
    using namespace std;

    int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;


    // Ваш код:
    int counter = 0;
    while(n > 0) {
        n /= 10;
        
      
        counter++;
       
    }
    cout << counter;



    return 0;
    }

Задание 7

    #include <iostream>
    using namespace std;

    int main() {
     int n;
     cin >> n;
 
     if (n <= 1) {
     cout << "Не простое" << endl;
     return 0;
    }
 

     bool isPrime = true;
     for (int i = 2; i * i <= n; i++) {
     if (n % i == 0) {
     isPrime = false;
     break;
      }
    }
 

     if (isPrime) {
     cout << "Простое" << endl;
    } else {
     cout << "Не простое" << endl;
    }
 
     return 0;
    }

Задание 8

    #include <iostream>
    using namespace std;

    int main() {
    setlocale(LC_ALL, "Russian");

    int n;
    cin >> n;

    // Ваш код:
    int i = 1;
    while(i <= n) {
  
        int j = 1;
        cout << endl;
        while(j <= n) {
            cout << i * j << ' ';
            
            j++;
        }
        i++;
    }


    return 0;
    }
