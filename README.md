# rectanguloxlado
package tarea;

public class PoligonoRegular {
    private int n;          
    private double lado;    
    private double x;      
    private double y;       

    
    public PoligonoRegular() {
        this.n = 3;
        this.lado = 1.0;
        this.x = 0.0;
        this.y = 0.0;
    }

    public PoligonoRegular(int n, double lado) {
        this.n = n;
        this.lado = lado;
        this.x = 0.0;
        this.y = 0.0;
    }

    public PoligonoRegular(int n, double lado, double x, double y) {
        this.n = n;
        this.lado = lado;
        this.x = x;
        this.y = y;
    }

    public double getPerimetro() {
        return n * lado;
    }

    public double getArea() {
        double area = (n * Math.pow(lado, 2)) / (4 * Math.tan(Math.PI / n));
        return area;
    }

    public int getN() {
        return n;
    }

    public double getLado() {
        return lado;
    }

    public double getX() {
        return x;
    }

    public double getY() {
        return y;
    }
}


# part2
package tarea;

public class PruebaPoligono {
    public static void main(String[] args) {
        PoligonoRegular p1 = new PoligonoRegular(); 
        PoligonoRegular p2 = new PoligonoRegular(6, 4); 
        PoligonoRegular p3 = new PoligonoRegular(10, 4, 5.6, 7.8);

        System.out.println("Polígono 1:");
        System.out.println("Perímetro: " + p1.getPerimetro());
        System.out.println("Área: " + p1.getArea());


        System.out.println("\nPolígono 2:");
        System.out.println("Perímetro: " + p2.getPerimetro());
        System.out.println("Área: " + p2.getArea());

        System.out.println("\nPolígono 3:");
        System.out.println("Perímetro: " + p3.getPerimetro());
        System.out.println("Área: " + p3.getArea());
    }
}
