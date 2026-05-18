# programaci-n-con-esp-32
control de relay, ventilador, lm35con esp-32


Para que la computadora entienda los datos, la ESP32 solo debe imprimir el valor numérico de la temperatura por el puerto serie. Carga este código en tu ESP32 mediante Thonny:

'''python
from machine import Pin, ADC
import time

adc = ADC(Pin(36))
adc.atten(ADC.ATTN_11DB)
relay = Pin(26, Pin.OUT)
UMBRAL_TEMP = 30.0 

while True:
    valor_adc = adc.read()
    voltaje = (valor_adc * 3300) / 4095
    temp = voltaje / 10
    
    #Control local del relay
    if temp >= UMBRAL_TEMP:
        relay.value(1)
        estado_motor = "ENCENDIDO"
    else:
        relay.value(0)
        estado_motor = "APAGADO"
        
    #Envía los datos limpios a la computadora: "temperatura,estado"
    print("{:.1f},{}".format(temp, estado_motor))
    
    time.sleep(1)
   


'''
 <img width="957" height="1032" alt="image" src="https://github.com/user-attachments/assets/ab5618d8-db7e-4e87-9b71-f8778d5dc156" />
# 2. Código del Dashboard en Tkinter (Ejecutar en la PC)

import tkinter as tk
from tkinter import ttk
import serial
import threading

#Configuración del Puerto Serie ---
#NOTA: Cambia 'COM3' por el puerto real de tu ESP32 (ej. '/dev/ttyUSB0' en Linux/Mac)
PUERTO_SERIE = 'COM3' 
BAUDIOS = 115200

#Funciones de Lógica ---
def leer_datos_esp32():
    try:
        ser = serial.Serial(PUERTO_SERIE, BAUDIOS, timeout=1)
        while True:
            if ser.in_waiting > 0:
                linea = ser.readline().decode('utf-8').strip()
                if linea:
                    # Separa el texto recibido por la coma
                    datos = linea.split(',')
                    if len(datos) == 2:
                        temp, estado = datos[0], datos[1]
                        
                        # Actualiza la interfaz de forma segura
                        root.after(0, actualizar_interfaz, temp, estado)
    except Exception as e:
        root.after(0, mostrar_error, str(e))

def actualizar_interfaz(temp, estado):
    lbl_temp_valor.config(text=f"{temp} °C")
    lbl_estado_valor.config(text=estado)
    
    # Cambia colores según el estado del motor
    if estado == "ENCENDIDO":
        lbl_estado_valor.config(foreground="red")
    else:
        lbl_estado_valor.config(foreground="green")

def mostrar_error(error_msg):
    lbl_temp_valor.config(text="Error", foreground="gray")
    lbl_estado_valor.config(text="Desconectado", foreground="gray")
    print(f"Error de conexión: {error_msg}")

#Diseño de la Interfaz Gráfica (Tkinter) ---
root = tk.Tk()
root.title("Dashboard de Control - ESP32")
root.geometry("400x300")
root.configure(bg="#f0f0f0")

#Estilos
estilo = ttk.Style()
estilo.configure("TLabel", background="#f0f0f0", font=("Arial", 14))
estilo.configure("Titulo.TLabel", font=("Arial", 18, "bold"))

#Título Principal
lbl_titulo = ttk.Label(root, text="Monitoreo de Ventilador", style="Titulo.TLabel")
lbl_titulo.pack(pady=20)

#Contenedor de Temperatura
frame_temp = ttk.Frame(root, padding=10)
frame_temp.pack(pady=10)
lbl_temp_txt = ttk.Label(frame_temp, text="Temperatura Actual:")
lbl_temp_txt.grid(row=0, column=0, padx=10)
lbl_temp_valor = ttk.Label(frame_temp, text="-- °C", font=("Arial", 24, "bold"), foreground="#0056b3")
lbl_temp_valor.grid(row=0, column=1, padx=10)

#Contenedor de Estado del Motor
frame_estado = ttk.Frame(root, padding=10)
frame_estado.pack(pady=10)
lbl_estado_txt = ttk.Label(frame_estado, text="Estado del Motor:")
lbl_estado_txt.grid(row=0, column=0, padx=10)
lbl_estado_valor = ttk.Label(frame_estado, text="Buscando...", font=("Arial", 16, "bold"))
lbl_estado_valor.grid(row=0, column=1, padx=10)

#Hilo secundario para no congelar la ventana ---
hilo_serial = threading.Thread(target=leer_datos_esp32, daemon=True)
hilo_serial.start()

#Arranca el bucle de la aplicación gráfica
root.mainloop()

''' 
Instrucciones de uso rápidoConecta tu ESP32 a la PC.Revisa en Thonny en qué puerto COM está conectada.Modifica la variable PUERTO_SERIE = 'COM3' en el código de Tkinter con tu número de puerto correcto.Cierra la conexión de Thonny (o dale al botón "Stop") para liberar el puerto antes de ejecutar el script de Tkinter, ya que dos programas no pueden leer el mismo puerto USB al mismo tiempo.
<img width="1287" height="628" alt="image" src="https://github.com/user-attachments/assets/851f525d-7bfe-4777-a246-f07be3ec42b3" />

