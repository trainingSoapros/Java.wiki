**La clase  AppMain **

```java

package mx.edu.uam.practica3;

import mx.edu.uam.practica3.control.ControlTv;
import mx.edu.uam.practica3.control.ControlVentilador;
import mx.edu.uam.practica3.electrodomestico.Television;
import mx.edu.uam.practica3.electrodomestico.Ventilador;


public class AppMain {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // TODO code application logic here
        Television television = new Television("SONY", 15, false, 5, 950, 10, 100);
        ControlTv controlTv = new ControlTv();
        
        controlTv.powerTv(television);
        System.out.println("cambios en volumen");
        controlTv.subeVolumen(television);
        controlTv.bajaVolumen(television);
        System.out.println("cambios en canal");
        controlTv.subeCanal(television);
        controlTv.bajaCanal(television);
        controlTv.cambiaCanal(television, 700);
        
        System.out.println("");
        
        Ventilador ventilador = new Ventilador("AIRE", 90, false, 10, 50);
        ControlVentilador controlVent = new ControlVentilador();
        
        controlVent.powerVentilador(ventilador);
        System.out.println("cambios en velocidad");
        controlVent.subeVelocidad(ventilador);
        controlVent.bajaVelocidad(ventilador);
        controlVent.cambiaVelocidad(ventilador, 40);
        
        System.out.println("");
        
    }
    
}
```


La case 

```java

package mx.edu.uam.practica3.electrodomestico;

/**
 *
 * @author AlfonsoLomas
 */
public class Ventilador {
    public String marca;
    public int tamanio;
    public boolean encendido;
    public int velocidadActual;
    public int velocidadMaxima;

    public Ventilador(String marca, int tamanio, boolean encendido, int velocidadActual, int velocidadMaxima) {
        this.marca = marca;
        this.tamanio = tamanio;
        this.encendido = encendido;
        this.velocidadActual = velocidadActual;
        this.velocidadMaxima = velocidadMaxima;
    }

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    public int getTamanio() {
        return tamanio;
    }

    public void setTamanio(int tamanio) {
        this.tamanio = tamanio;
    }

    public boolean isEncendido() {
        return encendido;
    }

    public void setEncendido(boolean encendido) {
        this.encendido = encendido;
    }

    public int getVelocidadActual() {
        return velocidadActual;
    }

    public void setVelocidadActual(int velocidadActual) {
        this.velocidadActual = velocidadActual;
    }

    public int getVelocidadMaxima() {
        return velocidadMaxima;
    }

    public void setVelocidadMaxima(int velocidadMaxima) {
        this.velocidadMaxima = velocidadMaxima;
    }
    
    
}

```

La case 

```java

package mx.edu.uam.practica3.electrodomestico;

/**
 *
 * @author AlfonsoLomas
 */
public class Television {
    public String marca;
    public int tamanio;
    public boolean encendido;
    public int canalActual;
    public int canalMaximo;
    public int volumenActual;
    public int volumenMaximo;

    public Television(String marca, int tamanio, boolean encendido, int canalActual, int canalMaximo, int volumenActual, int volumenMaximo) {
        this.marca = marca;
        this.tamanio = tamanio;
        this.encendido = encendido;
        this.canalActual = canalActual;
        this.canalMaximo = canalMaximo;
        this.volumenActual = volumenActual;
        this.volumenMaximo = volumenMaximo;
    }

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    public int getTamanio() {
        return tamanio;
    }

    public void setTamanio(int tamanio) {
        this.tamanio = tamanio;
    }

    public boolean isEncendido() {
        return encendido;
    }

    public void setEncendido(boolean encendido) {
        this.encendido = encendido;
    }

    public int getCanalActual() {
        return canalActual;
    }

    public void setCanalActual(int canalActual) {
        this.canalActual = canalActual;
    }

    public int getVolumenActual() {
        return volumenActual;
    }

    public int getCanalMaximo() {
        return canalMaximo;
    }

    public void setCanalMaximo(int canalMaximo) {
        this.canalMaximo = canalMaximo;
    }

    public void setVolumenActual(int volumenActual) {
        this.volumenActual = volumenActual;
    }

    public int getVolumenMaximo() {
        return volumenMaximo;
    }

    public void setVolumenMaximo(int volumenMaximo) {
        this.volumenMaximo = volumenMaximo;
    }
    
    
}

```
La case 

```java

package mx.edu.uam.practica3.electrodomestico;

/**
 *
 * @author AlfonsoLomas
 */
public class Radio {
    public String marca;
    public int tamanio;
    public boolean encendido;
    public int estacionActual;
    public int volumenActual;
    public int volumenMaximo;
    public String frecuencia;

    public Radio(String marca, int tamanio, boolean encendido, int estacionActual, int volumenActual, int volumenMaximo) {
        this.marca = marca;
        this.tamanio = tamanio;
        this.encendido = encendido;
        this.estacionActual = estacionActual;
        this.volumenActual = volumenActual;
        this.volumenMaximo = volumenMaximo;
    }

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    public int getTamanio() {
        return tamanio;
    }

    public void setTamanio(int tamanio) {
        this.tamanio = tamanio;
    }

    public boolean isEncendido() {
        return encendido;
    }

    public void setEncendido(boolean encendido) {
        this.encendido = encendido;
    }

    public int getEstacionActual() {
        return estacionActual;
    }

    public void setEstacionActual(int estacionActual) {
        this.estacionActual = estacionActual;
    }

    public int getVolumenActual() {
        return volumenActual;
    }

    public void setVolumenActual(int volumenActual) {
        this.volumenActual = volumenActual;
    }

    public int getVolumenMaximo() {
        return volumenMaximo;
    }

    public void setVolumenMaximo(int volumenMaximo) {
        this.volumenMaximo = volumenMaximo;
    }

    public String getFrecuencia() {
        return frecuencia;
    }

    public void setFrecuencia(String frecuencia) {
        this.frecuencia = frecuencia;
    }
    
        
    
    
}

```
La case 

```java
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package mx.edu.uam.practica3.electrodomestico;

/**
 *
 * @author AlfonsoLomas
 */
public class BlueRay {
    public String marca;
    public int tamanio;
    public boolean encendido;
    public int volumenActual;
    public int volumenMaximo;
    public boolean reproducir;
    public boolean conectarInternet;
    public boolean existeDvd;
    public boolean avanzarCapitulo;
    public boolean regresarCapitulo;

    public BlueRay(String marca, int tamanio, boolean encendido, int volumenActual, int volumenMaximo, boolean reproducir, boolean conectarInternet, boolean existeDvd, boolean avanzarCapitulo, boolean regresarCapitulo) {
        this.marca = marca;
        this.tamanio = tamanio;
        this.encendido = encendido;
        this.volumenActual = volumenActual;
        this.volumenMaximo = volumenMaximo;
        this.reproducir = reproducir;
        this.conectarInternet = conectarInternet;
        this.existeDvd = existeDvd;
        this.avanzarCapitulo = avanzarCapitulo;
        this.regresarCapitulo = regresarCapitulo;
    }

    public String getMarca() {
        return marca;
    }

    public void setMarca(String marca) {
        this.marca = marca;
    }

    public int getTamanio() {
        return tamanio;
    }

    public void setTamanio(int tamanio) {
        this.tamanio = tamanio;
    }

    public boolean isEncendido() {
        return encendido;
    }

    public void setEncendido(boolean encendido) {
        this.encendido = encendido;
    }

    public int getVolumenActual() {
        return volumenActual;
    }

    public void setVolumenActual(int volumenActual) {
        this.volumenActual = volumenActual;
    }

    public int getVolumenMaximo() {
        return volumenMaximo;
    }

    public void setVolumenMaximo(int volumenMaximo) {
        this.volumenMaximo = volumenMaximo;
    }

    public boolean isReproducir() {
        return reproducir;
    }

    public void setReproducir(boolean reproducir) {
        this.reproducir = reproducir;
    }

    public boolean isConectarInternet() {
        return conectarInternet;
    }

    public void setConectarInternet(boolean conectarInternet) {
        this.conectarInternet = conectarInternet;
    }

    public boolean isExisteDvd() {
        return existeDvd;
    }

    public void setExisteDvd(boolean existeDvd) {
        this.existeDvd = existeDvd;
    }

    public boolean isAvanzarCapitulo() {
        return avanzarCapitulo;
    }

    public void setAvanzarCapitulo(boolean avanzarCapitulo) {
        this.avanzarCapitulo = avanzarCapitulo;
    }

    public boolean isRegresarCapitulo() {
        return regresarCapitulo;
    }

    public void setRegresarCapitulo(boolean regresarCapitulo) {
        this.regresarCapitulo = regresarCapitulo;
    }
    
    
}

```
La case 

```java
package mx.edu.uam.practica3.control;

import mx.edu.uam.practica3.electrodomestico.Ventilador;

/**
 *
 * @author invited
 */
public class ControlVentilador {

    public void powerVentilador(Ventilador ventilador) {
        if (ventilador.encendido) {
            ventilador.setEncendido(false);
            System.out.println("El ventilador se esta apagando!!!");
        } else {
            ventilador.setEncendido(true);
            System.out.println("El ventilador se acaba de encender");
            System.out.println("Velocidad: " + ventilador.getVelocidadActual());
        }
    }

    public void subeVelocidad(Ventilador ventilador) {
        if (ventilador.encendido) {
            if (ventilador.getVelocidadActual() < ventilador.getVelocidadMaxima()) {
                ventilador.setVelocidadActual(ventilador.getVelocidadActual() + 1);
                System.out.println("Velocidad: " + ventilador.getVelocidadActual());
            } else {
                System.out.println("La velocidad està al màximo!");
                System.out.println("Velocidad: " + +ventilador.getVelocidadActual());
            }
        } else {
            System.out.println("Ventilador apagado");
        }
    }
    
    public void bajaVelocidad(Ventilador ventilador){
        if(ventilador.encendido){
            if(ventilador.getVelocidadActual() <= 0){
                ventilador.setVelocidadActual(0);
                System.out.println("La velocidad està al mìnimo!");
                System.out.println("Velocidad: " + +ventilador.getVelocidadActual());
            }else{
                ventilador.setVelocidadActual(ventilador.getVelocidadActual()-1);
                System.out.println("Velocidad: " + +ventilador.getVelocidadActual());
            }
        } else {
            System.out.println("Ventilador apagado");
        }
    }
    
    public void cambiaVelocidad(Ventilador ventilador, int velocidad){
        if(ventilador.encendido){
            ventilador.setVelocidadActual(velocidad);
            System.out.println("Velocidad: " + +ventilador.getVelocidadActual());
        } else {
            System.out.println("Ventilador apagado");
        }
    }

}

```
La case 

```java
package mx.edu.uam.practica3.control;

import mx.edu.uam.practica3.electrodomestico.Television;

/**
 *
 * @author AlfonsoLomas
 */
public class ControlTv {

    public void powerTv(Television tv) {
        if (tv.encendido) {
            tv.setEncendido(false);
            System.out.println("El televisor se esta apagando!!!");
        } else {
            tv.setEncendido(true);
            System.out.println("El televisor se acaba de encender");
            System.out.println("Volumen: " + tv.getVolumenActual());
            System.out.println("Canal: " + tv.getCanalActual());

        }
    }

    public void subeVolumen(Television tv) {
        if (tv.encendido) {
            if (tv.getVolumenActual() < tv.getVolumenMaximo()) {
                tv.setVolumenActual(tv.getVolumenActual() + 1);
                System.out.println("Volumen: " + tv.getVolumenActual());
            } else {
                System.out.println("El volumen està al màximo!!!");
                System.out.println("Volumen: " + tv.getVolumenActual());
            }
        } else {
            System.out.println("La tv està apagada");
        }
    }

    public void bajaVolumen(Television tv) {
        if (tv.encendido) {
            if (tv.getVolumenActual() <= 0) {
                tv.setVolumenActual(0);
                System.out.println("El volumen està al mìnimo");
                System.out.println("Volumen: " + tv.getVolumenActual());
            } else {
                tv.setVolumenActual(tv.getVolumenActual() - 1);
                System.out.println("Volumen: " + tv.getVolumenActual());
            }
        } else {
            System.out.println("La tv està apagada");
        }
    }

    public void subeCanal(Television tv) {
        if (tv.encendido) {
            if (tv.getCanalActual() < tv.getCanalMaximo()) {
                tv.setCanalActual(tv.getCanalActual() + 1);
                System.out.println("Canal: " + tv.getCanalActual());
            } else {
                tv.setCanalActual(1);
                System.out.println("Canal: " + tv.getCanalActual());
            }
        } else {
            System.out.println("La tv està apagada");
        }
    }

    public void bajaCanal(Television tv) {
        if (tv.encendido) {
            if (tv.getCanalActual() <= 1) {
                tv.setCanalActual(tv.getCanalMaximo());
                System.out.println("Canal: " + tv.getCanalActual());
            } else {
                tv.setCanalActual(tv.getCanalActual() - 1);
                System.out.println("Canal: " + tv.getCanalActual());
            }
        } else {
            System.out.println("La tv està apagada");
        }
    }

    public void cambiaCanal(Television tv, int canal) {
        if (tv.encendido) {
            tv.setCanalActual(canal);
            System.out.println("Canal: " + tv.getCanalActual());
        } else {
            System.out.println("La tv està apagada");
        }
    }

}

```
La case 

```java

package mx.edu.uam.practica3.control;

import mx.edu.uam.practica3.electrodomestico.Radio;

/**
 *
 * @author AlfonsoLomas
 */
public class ControlRadio {
    
    public void powerRadio(Radio radio){
        if(radio.encendido){
            radio.setEncendido(false);
            System.out.println("El radio se està apagando");
        }else{
            radio.setEncendido(true);
            System.out.println("El radio se acaba de encender");
            System.out.println("Marca: " + radio.getMarca());
            System.out.println("Estaciòn: " + radio.getEstacionActual());
            System.out.println("Volumen: " + radio.getVolumenActual());
            System.out.println("Frecuencia: " + radio.getFrecuencia());
        }
    }
    
    public void subeVolumen(Radio radio){
        
    }
    
}

```