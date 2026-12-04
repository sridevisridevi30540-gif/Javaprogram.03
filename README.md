class MatrixThread extends Thread
{
    int a[][], b[][], c[][];
    int row;

    MatrixThread(int a[][], int b[][], int c[][], int row)
    {
        this.a = a;
        this.b = b;
        this.c = c;
        this.row = row;
    }

    public void run()
    {
        for(int j = 0; j < 2; j++)
        {
            for(int k = 0; k < 2; k++)
            {
                c[row][j] += a[row][k] * b[k][j];
            }
        }
    }
}

class MatrixMultiply
{
    public static void main(String[] args) throws InterruptedException
    {
        int a[][] = {{1, 2}, {3, 4}};
        int b[][] = {{5, 6}, {7, 8}};
        int c[][] = new int[2][2];

        MatrixThread t1 = new MatrixThread(a, b, c, 0);
        MatrixThread t2 = new MatrixThread(a, b, c, 1);

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Result Matrix:");

        for(int i = 0; i < 2; i++)
        {
            for(int j = 0; j < 2; j++)
            {
                System.out.print(c[i][j] + " ");
            }
            System.out.println();
        }
    }
}# Javaprogram.03
