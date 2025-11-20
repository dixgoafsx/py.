import base64

# ---------------------------
# Clase Producto (POJO)
# ---------------------------

class Producto:
    def __init__(self, codigo, descripcion, stock, ubicacion):
        self.__codigo = codigo
        self.__descripcion = descripcion
        self.__stock = stock
        self.__ubicacion = ubicacion

    # codigo (solo GET) 
    @property
    def codigo(self):
        return self.__codigo

    # descripcion 
    @property1
    
    def descripcion(self):
        return self.__descripcion

    @descripcion.setter
    def descripcion(self, valor):
        self.__descripcion = valor

    # stock 
    @property
    def stock(self):
        return self.__stock

    @stock.setter
    def stock(self, valor):
        self.__stock = valor

    # ubicacion 
    @property
    def ubicacion(self):
        return self.__ubicacion

    @ubicacion.setter
    def ubicacion(self, valor):
        self.__ubicacion = valor

    def __str__(self):
        return f"{self.__codigo} | {self.__descripcion} | {self.__stock} | {self.__ubicacion}"



# --------------------------------
# Funciones de encriptación
# --------------------------------
def encriptar(texto):
    return base64.b64encode(texto.encode()).decode()

def desencriptar(texto):
    return base64.b64decode(texto.encode()).decode()


# --------------------------------
# DAO con lista como base de datos
# --------------------------------
class ProductoDAO:
    def __init__(self):
        self.db = []  # lista simulando tabla producto

    # ------------------------------
    # Insertar
    # ------------------------------
    def insertar(self, producto):
        try:
            producto.descripcion = encriptar(producto.descripcion)
            self.db.append(producto)
            return True
        except:
            return False

    # ------------------------------
    # Actualizar
    # ------------------------------
    def actualizar(self, producto):
        for p in self.db:
            if p.codigo == producto.codigo:
                p.descripcion = encriptar(producto.descripcion)
                p.stock = producto.stock
                p.ubicacion = producto.ubicacion
                return True
        return False

    # ------------------------------
    # Eliminar
    # ------------------------------
    def eliminar(self, codigo):
        for p in self.db:
            if p.codigo == codigo:
                self.db.remove(p)
                return True
        return False

    # ------------------------------
    # Buscar por código
    # ------------------------------
    def buscar_codigo(self, codigo):
        for p in self.db:
            if p.codigo == codigo:
                return p
        return None

    # -----------------------------------------
    # Buscar por descripción aproximada (LIKE)
    # -----------------------------------------
    def buscar_descripcion(self, texto):
        resultados = []
        for p in self.db:
            desc = desencriptar(p.descripcion)
            if texto.lower() in desc.lower():
                resultados.append(p)
        return resultados

    # ------------------------------
    # Listar inventario ordenado
    # ------------------------------
    def listar(self):
        return sorted(
            self.db,
            key=lambda x: (x.ubicacion, desencriptar(x.descripcion))
        )


dao = ProductoDAO()

def menu():
    while True:
        print("\n--- MENÚ PRODUCTOS ---")
        print("1. Ingresar producto")
        print("2. Modificar producto")
        print("3. Eliminar producto")
        print("4. Buscar por código")
        print("5. Buscar por descripción")
        print("6. Listar inventario")
        print("7. Salir")

        op = input("Opción: ")

        # ----------------------
        # INGRESAR
        # ----------------------
        if op == "1":
            codigo = int(input("Código: "))
            descripcion = input("Descripción: ")
            stock = int(input("Stock: "))
            ubicacion = input("Ubicación: ")

            p = Producto(codigo, descripcion, stock, ubicacion)
            if dao.insertar(p):
                print("Producto ingresado.")
            else:
                print("Error al ingresar.")

        # ----------------------
        # MODIFICAR
        # ----------------------
        elif op == "2":
            codigo = int(input("Código a modificar: "))
            prod = dao.buscar_codigo(codigo)

            if prod:
                desc = input("Nueva descripción: ")
                stk = int(input("Nuevo stock: "))
                ubi = input("Nueva ubicación: ")

                prod.descripcion = desc
                prod.stock = stk
                prod.ubicacion = ubi

                if dao.actualizar(prod):
                    print("Producto actualizado.")
                else:
                    print("Error actualizando.")
            else:
                print("No existe ese código.")

        # ----------------------
        # ELIMINAR
        # ----------------------
        elif op == "3":
            codigo = int(input("Código a eliminar: "))
            if dao.eliminar(codigo):
                print("Producto eliminado.")
            else:
                print("Código no existe.")

        # ----------------------
        # BUSCAR CÓDIGO
        # ----------------------
        elif op == "4":
            codigo = int(input("Código a buscar: "))
            prod = dao.buscar_codigo(codigo)
            if prod:
                print(prod.codigo, desencriptar(prod.descripcion), prod.stock, prod.ubicacion)
            else:
                print("No existe ese código.")

        # ----------------------
        # BUSCAR DESCRIPCIÓN
        # ----------------------
        elif op == "5":
            texto = input("Texto a buscar: ")
            resultados = dao.buscar_descripcion(texto)
            for p in resultados:
                print(p.codigo, desencriptar(p.descripcion), p.stock, p.ubicacion)

        # ----------------------
        # LISTAR INVENTARIO
        # ----------------------
        elif op == "6":
            lista = dao.listar()
            for p in lista:
                print(p.codigo, desencriptar(p.descripcion), p.stock, p.ubicacion)

        elif op == "7":
            break

        else:
            print("Opción inválida.")

menu()
