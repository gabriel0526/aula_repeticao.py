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

