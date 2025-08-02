const readline = require('node:readline');
const fs = require('node:fs/promises'); // Para leer archivos .txt
const { Libro, Revista, Articulo } = require('./titulo');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

const ask = (question) => new Promise((resolve, reject) => {
    rl.question(question, (answer) => answer ? resolve(answer) : reject("Entrada inválida"));
});

let baseDatos = [];

const DB_PATH = './data/db.json';

// PERSISTENCIA 

// Cargar base de datos desde archivo
const cargarBaseDatos = async () => {
    try {
        const data = await fs.readFile(DB_PATH, 'utf-8');
        const json = JSON.parse(data);

        baseDatos = json.map(item => {
            switch (item.tipo) {
                case 'Libro': return new Libro(item.nombre, item.autor, item.archivoContenido, item.contenido);
                case 'Revista': return new Revista(item.nombre, item.autor, item.archivoContenido, item.contenido);
                case 'Articulo': return new Articulo(item.nombre, item.autor, item.archivoContenido, item.contenido);
                default: return null;
            }
        }).filter(Boolean); // Elimina posibles null
    } catch {
        baseDatos = [];
    }
};

// Guardar base de datos en archivo
const guardarBaseDatos = async () => {
    try {
        await fs.writeFile(DB_PATH, JSON.stringify(baseDatos, null, 2));
    } catch (error) {
        console.error("Error al guardar base de datos:", error);
    }
};

// CRUD 

const crearTitulo = async () => {
    console.log('\n--- Crear nuevo título ---');

    const tipo = await ask("Tipo (Libro/Revista/Articulo): ");
    const nombre = await ask("Nombre del título: ");
    const autor = await ask("Autor: ");
    const archivo = await ask("Nombre del archivo (ej. archivo1.txt): ");

    try {
        const contenido = await fs.readFile(`./data/${archivo}`, 'utf-8');

        let nuevo;
        switch (tipo.toLowerCase()) {
            case 'libro':
                nuevo = new Libro(nombre, autor, archivo, contenido);
                break;
            case 'revista':
                nuevo = new Revista(nombre, autor, archivo, contenido);
                break;
            case 'articulo':
                nuevo = new Articulo(nombre, autor, archivo, contenido);
                break;
            default:
                console.log("Tipo inválido.");
                return;
        }

        baseDatos.push(nuevo);
        await guardarBaseDatos(); //  Persistencia
        console.log(" Título creado correctamente.");
    } catch (err) {
        console.log(" Error al leer archivo. Asegúrate que exista en la carpeta /data.");
    }
};

const listarTitulos = () => {
    console.log('\n--- Lista de títulos ---');
    if (baseDatos.length === 0) return console.log("No hay títulos registrados.");
    baseDatos.forEach((t, i) => {
        console.log(`${i + 1}. [${t.tipo}] "${t.nombre}" por ${t.autor}`);
    });
};

const actualizarTitulo = async () => {
    listarTitulos();
    const indice = await ask("Número del título que deseas actualizar: ");
    const i = parseInt(indice) - 1;

    if (isNaN(i) || i < 0 || i >= baseDatos.length) {
        console.log(" Índice inválido.");
        return;
    }

    const titulo = baseDatos[i];

    const nuevoNombre = await ask(`Nuevo nombre [${titulo.nombre}]: `);
    const nuevoAutor = await ask(`Nuevo autor [${titulo.autor}]: `);
    const nuevoArchivo = await ask(`Nuevo archivo [${titulo.archivoContenido}]: `);

    if (nuevoNombre.trim()) titulo.nombre = nuevoNombre;
    if (nuevoAutor.trim()) titulo.autor = nuevoAutor;

    if (nuevoArchivo.trim()) {
        try {
            const nuevoContenido = await fs.readFile(`./data/${nuevoArchivo}`, 'utf-8');
            titulo.archivoContenido = nuevoArchivo;
            titulo.contenido = nuevoContenido;
        } catch {
            console.log(" Archivo no encontrado. Se mantiene el contenido anterior.");
        }
    }

    await guardarBaseDatos(); //  Persistencia
    console.log(" Título actualizado correctamente.");
};

const eliminarTitulo = async () => {
    listarTitulos();
    const indice = await ask("Número del título que deseas eliminar: ");
    const i = parseInt(indice) - 1;

    if (isNaN(i) || i < 0 || i >= baseDatos.length) {
        console.log(" Índice inválido.");
        return;
    }

    const eliminado = baseDatos.splice(i, 1);
    await guardarBaseDatos(); //  Persistencia
    console.log(` "${eliminado[0].nombre}" fue eliminado correctamente.`);
};

// MENÚ 

const menu = async () => {
    await cargarBaseDatos(); // Cargar datos al iniciar

    let opcion;
    do {
        console.log("\n Menú de Biblioteca");
        console.log("1. Crear título");
        console.log("2. Listar títulos");
        console.log("3. Actualizar título");
        console.log("4. Eliminar título");
        console.log("5. Salir");

        opcion = await ask("Selecciona una opción: ");

        switch (opcion) {
            case '1':
                await crearTitulo();
                break;
            case '2':
                listarTitulos();
                break;
            case '3':
                await actualizarTitulo();
                break;
            case '4':
                await eliminarTitulo();
                break;
            case '5':
                console.log("¡Hasta luego!");
                break;
            default:
                console.log(" Opción no válida.");
        }
    } while (opcion !== '5');

    rl.close();
};

menu();

