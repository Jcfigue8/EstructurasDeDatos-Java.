import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.Arrays;

/**
 * Clase que representa una persona con nombre, edad y fecha de nacimiento.
 * Implementa Comparable para ordenar por fechaNacimiento.
 */
class Persona implements Comparable<Persona> {
    private String nombre;
    private int edad;
    private LocalDate fechaNacimiento;

    public Persona(String nombre, int edad, String fechaNacimiento) {
        this.nombre = nombre;
        this.edad = edad;
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        this.fechaNacimiento = LocalDate.parse(fechaNacimiento, formatter);
    }

    public String getNombre() { return nombre; }
    public int getEdad() { return edad; }
    public LocalDate getFechaNacimiento() { return fechaNacimiento; }

    @Override
    public int compareTo(Persona otra) {
        return this.fechaNacimiento.compareTo(otra.fechaNacimiento);
    }

    @Override
    public String toString() {
        return "{" + nombre + ", " + edad + " años, Nacido: " + fechaNacimiento + "}";
    }
}

/**
 * Clase principal para pruebas de ordenamiento y búsqueda en arreglo de Personas.
 */
public class Main {

    // Bubble Sort
    public static void bubbleSort(Persona[] arr) {
        int n = arr.length;
        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < n - i - 1; j++) {
                if (arr[j].compareTo(arr[j + 1]) > 0) {
                    Persona temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }
    }

    // QuickSort
    public static void quickSort(Persona[] arr, int low, int high) {
        if (low < high) {
            int pi = partition(arr, low, high);
            quickSort(arr, low, pi - 1);
            quickSort(arr, pi + 1, high);
        }
    }

    private static int partition(Persona[] arr, int low, int high) {
        Persona pivot = arr[high];
        int i = low - 1;
        for (int j = low; j < high; j++) {
            if (arr[j].compareTo(pivot) <= 0) {
                i++;
                Persona temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }
        Persona temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;
        return i + 1;
    }

    // MergeSort
    public static void mergeSort(Persona[] arr, int l, int r) {
        if (l < r) {
            int m = (l + r) / 2;
            mergeSort(arr, l, m);
            mergeSort(arr, m + 1, r);
            merge(arr, l, m, r);
        }
    }

    private static void merge(Persona[] arr, int l, int m, int r) {
        int n1 = m - l + 1;
        int n2 = r - m;

        Persona[] L = new Persona[n1];
        Persona[] R = new Persona[n2];

        for (int i = 0; i < n1; ++i) L[i] = arr[l + i];
        for (int j = 0; j < n2; ++j) R[j] = arr[m + 1 + j];

        int i = 0, j = 0, k = l;
        while (i < n1 && j < n2) {
            if (L[i].compareTo(R[j]) <= 0) {
                arr[k++] = L[i++];
            } else {
                arr[k++] = R[j++];
            }
        }
        while (i < n1) arr[k++] = L[i++];
        while (j < n2) arr[k++] = R[j++];
    }

    // Búsqueda Binaria (iterativa)
    public static int busquedaBinaria(Persona[] arr, Persona clave) {
        int inicio = 0, fin = arr.length - 1;
        while (inicio <= fin) {
            int medio = (inicio + fin) / 2;
            int cmp = arr[medio].compareTo(clave);
            if (cmp == 0) return medio;
            if (cmp < 0) inicio = medio + 1;
            else fin = medio - 1;
        }
        return -1; // no encontrado
    }

    public static void main(String[] args) {
        Persona[] personas = {
            new Persona("Carlos", 30, "15/04/1993"),
            new Persona("Ana", 25, "10/08/1998"),
            new Persona("Pedro", 40, "05/01/1983"),
            new Persona("María", 22, "22/12/2001")
        };

        System.out.println("Arreglo original:");
        System.out.println(Arrays.toString(personas));

        // Ordenamiento con BubbleSort
        Persona[] copia1 = Arrays.copyOf(personas, personas.length);
        bubbleSort(copia1);
        System.out.println("\nOrdenado con BubbleSort:");
        System.out.println(Arrays.toString(copia1));

        // Ordenamiento con QuickSort
        Persona[] copia2 = Arrays.copyOf(personas, personas.length);
        quickSort(copia2, 0, copia2.length - 1);
        System.out.println("\nOrdenado con QuickSort:");
        System.out.println(Arrays.toString(copia2));

        // Ordenamiento con MergeSort
        Persona[] copia3 = Arrays.copyOf(personas, personas.length);
        mergeSort(copia3, 0, copia3.length - 1);
        System.out.println("\nOrdenado con MergeSort:");
        System.out.println(Arrays.toString(copia3));

        // Búsqueda binaria
        Persona clave = new Persona("Ana", 25, "10/08/1998");
        int pos = busquedaBinaria(copia2, clave); // usar un arreglo ordenado
        if (pos >= 0) {
            System.out.println("\nPersona encontrada en posición " + pos + ": " + copia2[pos]);
        } else {
            System.out.println("\nPersona no encontrada.");
        }
    }
}

