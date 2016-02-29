Welcome to the IV122 wiki!

<code>
def collatz_pocet_kroku(n):
    pocet_kroku = 0
    while(n!=1):
        pocet_kroku+=1
        #print(n)
        if n % 2 == 0:
            n = n // 2
        else:
            n = 3*n +1
    return pocet_kroku
</code>