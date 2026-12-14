```cpp
#include <cstdlib>
#include <iostream>
#include <string>
#include <vector>
using namespace std;

class Computadora {
private:
    string codigo;
    string marca;
    int memoriaRAM;
    bool disponible;
    bool danada;

public:
    Computadora(string cod, string mar, int ram)
        : codigo(cod), marca(mar), memoriaRAM(1), disponible(true), danada(false) {
        setMemoriaRAM(ram);
    }

    // Metodos get
    string getCodigo() const { return codigo; }
    string getMarca() const { return marca; }
    int getMemoriaRAM() const { return memoriaRAM; }
    bool getDisponible() const { return disponible; }
    bool getDanada() const { return danada; }

    // Metodos set (el estado solo cambia mediante las operaciones)
    void setCodigo(string cod) { codigo = cod; }
    void setMarca(string mar) { marca = mar; }
    bool setMemoriaRAM(int ram) {
        if (ram <= 0) return false;
        memoriaRAM = ram;
        return true;
    }

    void asignar() {
        if (danada) {
            cout << "No se puede asignar: el equipo esta danado.\n";
        } else if (!disponible) {
            cout << "No se puede asignar: el equipo ya esta ocupado.\n";
        } else {
            disponible = false;
            cout << "Equipo asignado correctamente.\n";
        }
    }

    void liberar() {
        if (disponible) {
            cout << "No se puede liberar: el equipo no esta ocupado.\n";
        } else {
            disponible = true;
            cout << "Equipo liberado correctamente.\n";
        }
    }

    void reportarDano() {
        if (danada) {
            cout << "El equipo ya tiene un dano reportado.\n";
        } else {
            danada = true;
            cout << "Dano reportado correctamente.\n";
        }
    }

    void reparar() {
        if (!danada) {
            cout << "No se puede reparar: el equipo no esta danado.\n";
        } else {
            danada = false;
            cout << "Equipo reparado correctamente.\n";
        }
    }

    void mostrarInformacion() const {
        cout << "Codigo: " << codigo
             << " | Marca: " << marca
             << " | RAM: " << memoriaRAM << " GB"
             << " | Estado: " << (disponible ? "Disponible" : "Ocupado")
             << " | Danada: " << (danada ? "Si" : "No") << "\n";
    }
};

string leerTexto(const string& mensaje) {
    string texto;
    while (true) {
        cout << mensaje;
        if (!getline(cin, texto)) exit(0);
        if (texto.find_first_not_of(" \t") != string::npos) return texto;
        cout << "El dato no puede estar vacio.\n";
    }
}

int leerEntero(const string& mensaje) {
    while (true) {
        string texto = leerTexto(mensaje);
        // Solo digitos y hasta 6 cifras para evitar desbordamientos
        if (texto.size() <= 6 && texto.find_first_not_of("0123456789") == string::npos) {
            return stoi(texto);
        }
        cout << "Entrada no valida. Escriba un numero entero.\n";
    }
}

int leerRAM() {
    while (true) {
        int ram = leerEntero("Memoria RAM (GB): ");
        if (ram > 0) return ram;
        cout << "La RAM debe ser mayor que cero.\n";
    }
}

bool codigoRepetido(const vector<Computadora>& equipos, const string& codigo) {
    for (const Computadora& pc : equipos) {
        if (pc.getCodigo() == codigo) return true;
    }
    return false;
}

void registrarEquipo(vector<Computadora>& equipos) {
    cout << "\n--- Registro del equipo " << equipos.size() + 1 << " ---\n";
    string codigo = leerTexto("Codigo: ");
    while (codigoRepetido(equipos, codigo)) {
        cout << "Ese codigo ya existe.\n";
        codigo = leerTexto("Codigo: ");
    }
    string marca = leerTexto("Marca: ");
    int ram = leerRAM();
    equipos.push_back(Computadora(codigo, marca, ram));
}

void mostrarTodos(const vector<Computadora>& equipos) {
    cout << "\n--- Lista de equipos ---\n";
    for (size_t i = 0; i < equipos.size(); i++) {
        cout << i + 1 << ". ";
        equipos[i].mostrarInformacion();
    }
}

int elegirEquipo(const vector<Computadora>& equipos) {
    mostrarTodos(equipos);
    while (true) {
        int numero = leerEntero("Numero del equipo: ");
        if (numero >= 1 && numero <= static_cast<int>(equipos.size())) return numero - 1;
        cout << "Ese equipo no existe.\n";
    }
}

void menuEquipo(Computadora& pc) {
    int opcion;
    do {
        cout << "\n--- Equipo " << pc.getCodigo() << " ---\n"
             << "1. Asignar\n2. Liberar\n3. Reportar dano\n4. Reparar\n"
             << "5. Mostrar informacion\n6. Cambiar RAM\n0. Volver\n";
        opcion = leerEntero("Opcion: ");
        switch (opcion) {
            case 1: pc.asignar(); break;
            case 2: pc.liberar(); break;
            case 3: pc.reportarDano(); break;
            case 4: pc.reparar(); break;
            case 5: pc.mostrarInformacion(); break;
            case 6:
                pc.setMemoriaRAM(leerRAM());
                cout << "RAM actualizada.\n";
                break;
            case 0: break;
            default: cout << "Opcion no valida.\n";
        }
    } while (opcion != 0);
}

int main() {
    vector<Computadora> equipos;

    cout << "=== Laboratorio de Informatica - Los Sabios ===\n";
    int cantidad = leerEntero("Cuantos equipos desea registrar (minimo 3): ");
    while (cantidad < 3 || cantidad > 100) {
        cout << "Debe registrar entre 3 y 100 equipos.\n";
        cantidad = leerEntero("Cuantos equipos desea registrar (minimo 3): ");
    }
    for (int i = 0; i < cantidad; i++) registrarEquipo(equipos);

    int opcion;
    do {
        cout << "\n=== Menu principal ===\n"
             << "1. Elegir un equipo\n2. Mostrar todos los equipos\n0. Salir\n";
        opcion = leerEntero("Opcion: ");
        switch (opcion) {
            case 1: menuEquipo(equipos[elegirEquipo(equipos)]); break;
            case 2: mostrarTodos(equipos); break;
            case 0: cout << "Programa finalizado.\n"; break;
            default: cout << "Opcion no valida.\n";
        }
    } while (opcion != 0);
    return 0;
}
```