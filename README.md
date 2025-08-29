# Programación Orientado a Objetos con Csharp

### Como crear un proyecto en c# en consola 
```bash
dotnet new console
```
### Estructura de clase en c#
```csharp
class Program
{
    public class Gato : IMascota
{
    public string? Nombre { get; set; }
    public int Edad { get; set; }
    public Gato(string nombre, int edad)
    {
        Nombre = nombre;
        Edad = edad;
    }
    public void HacerSonido()
    {
        Console.WriteLine($"Mi gato se llama {Nombre} y su edad: {Edad} años ");
        Console.WriteLine("Miau Maiu");
    }
}
}
-iniciar git
```bash
git init
```
agregar todos los cambios
```bash
git add .
```
-para poner nombre a la version
```bash
git commit -m "primera versión"
-para verificar la rama
```bash
git branch
```