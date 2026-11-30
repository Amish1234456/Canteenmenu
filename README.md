# Canteenmenu
Programming fundamentals 
#include <iostream>
using namespace std;

int main() {
    int choice;
    int total = 0;

    do {
        cout << "\n--- Canteen Menu ---" << endl;
        cout << "1 - Tea (Rs. 80)" << endl;
        cout << "2 - Sandwich (Rs. 200)" << endl;
        cout << "3 - Juice (Rs. 120)" << endl;
        cout << "0 - Finish Order" << endl;

        cout << "Enter choice: ";
        cin >> choice;

        if (choice == 1) {
            total = total + 80;
            cout << "Tea added." << endl;
        }
        else if (choice == 2) {
            total = total + 200;
            cout << "Sandwich added." << endl;
        }
        else if (choice == 3) {
            total = total + 120;
            cout << "Juice added." << endl;
        }
        else if (choice == 0) {
            cout << "Order finished." << endl;
        }
        else {
            cout << "Invalid choice!" << endl;
        }

    } while (choice != 0);

    cout << "\nTotal bill: Rs. " << total << endl;

    return 0;
}
