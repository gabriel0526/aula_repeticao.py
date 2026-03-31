# aula_repeticao.py

ex1- contar pares com while

inicio = int(input("Digite o início: "))
fim = int(input("Digite o fim: "))
contagem = 0
numero = inicio
while numero <= fim:
    if numero % 2 == 0:
        contagem += 1
    numero += 1 
print(contagem)        


ex3 simular login com while:

list = []
senha_correta = "biel2308"
while len(list) < 3:
    senha = input("Digite sua senha: ")
    list.append(senha)
    if senha == senha_correta:
        print("login feito!")
        break
    elif len(list) == 3 and senha != senha_correta:
        print(False)  

ex2 for somar impares

inicio = int(input("Digite o inicio: "))
fim = int(input("Digite o fim: "))
soma = 0
for numero in range (inicio, fim + 1):
    if numero % 2 != 0:
        soma = soma + numero

print(soma)        

ex4 fizzbuzz:

for numero in range(1, n + 1):
    if numero % 3 == 0 and numero % 5 == 0:
        print("Fizzbuzz")
    elif numero % 3 == 0:
        print("Fizz")
    elif numero % 5 == 0:
        print("Buzz")
    else:
        print(numero)            
