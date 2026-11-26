# media-de-alunos
sistema para aprovar e reprovara alunos levando e fazendo os calculos de suas medias 

n1 = int(input(" qual sua primeira nota? "))
n2 = int(input(" qual sua segunda nota? "))
n3 = int(input(" qual sua terceira nota? "))

media = (n1 + n2 + n3) / 3

if media < 5:
    print(f"sua media é {media:1f} e voce esta de reprovada(o)")

elif media > 7:
    print(f"sua media é {media:1f} e voce esta aprovado") 

elif media == 5 and media < 6.9:
    print(f"sua media é {media:1f} e voce esta de recuperação")   

