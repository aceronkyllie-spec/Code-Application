#include <iostream>
using namespace std;

int main() {
    string name, program;
    int id, age;
    float math, english, science, filipino;
    float average;

    cout << endl;
    cout << " STUDENT ACADEMIC TRACKER" <<endl <<endl;
    

    
    cout << "Enter Student ID: ";
    cin >> id;

    cout << "Enter Student Name: ";
    cin >> name;

    cout << "Enter Age: ";
    cin >> age;

    cout << "Enter Program: ";
    cin >> program;

    
    cout << endl << "ENTER SEMESTER GRADES" <<endl;

    cout << "Math: ";
    cin >> math;

    cout << "English: ";
    cin >> english;

    cout << "Science: ";
    cin >> science;

    cout << "Filipino: ";
    cin >> filipino;


    
    average = (math + english + science + filipino ) / 4;
    

    cout <<endl << endl;
    cout << " STUDENT RECORD" <<endl<<endl;
    

    cout << "Student ID: " << id << endl;
    cout << "Name: " << name << endl;
    cout << "Age: " << age << endl;
    cout << "Program: " << program << endl;

    cout << endl << "Average Grade: " << average << endl;
    

    if (average >= 90) {
        cout << "Status: Excellent" << endl;
    }
    else if (average >= 85) {
        cout << "Status: Very Good" <<endl;
    }
    else if (average >= 80) {
        cout << "Status: Good" <<endl;
    }
    else if (average >= 75) {
        cout << "Status: Passed" << endl;
    }
    else {
        cout << "Status: Failed " <<endl ;
    }

    cout << endl <<endl;
    cout << "      RECORD COMPLETE!" << endl << endl;

    return 0;
}
