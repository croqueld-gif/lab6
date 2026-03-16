#include <iostream>
using namespace std;

void duplicarNumero(int *num){
    *num = (*num) * 2;
}

int main(){

    int numero;
    int *p;

    cout << "Ingrese un numero entero: ";
    cin >> numero;

    p = &numero;

    cout << "\n EJERCICIO 1 " << endl;
    cout << "Valor de la variable: " << numero << endl;
    cout << "Direccion de memoria: " << &numero << endl;

    cout << "\n EJERCICIO 2 " << endl;
    cout << "Direccion almacenada en el puntero: " << p << endl;

    cout << "\n EJERCICIO 3 " << endl;
    cout << "Valor usando el puntero (*p): " << *p << endl;

    cout << "\n EJERCICIO 4 " << endl;
    cout << "Ingrese un nuevo valor para modificar la variable: ";
    cin >> *p;

    cout << "Nuevo valor de la variable: " << numero << endl;

    cout << "\n EJERCICIO 5 " << endl;
    duplicarNumero(&numero);
    cout << "Valor despues de duplicarlo: " << numero << endl;

    cout << "\n EJERCICIO 6 " << endl;
    cout << "Valor final de la variable: " << numero << endl;
    cout << "Direccion final en memoria: " << p << endl;
    cout << "Valor accedido nuevamente con puntero: " << *p << endl;

    return 0;
}
