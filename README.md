# python3
try:
    prix_initial = float(input("Prix du produit (€) : "))
except ValueError:
    print("Oups, il faut entrer un nombre pour le prix !")
    exit(1)

 fonctionnent pareil
statut = input("Êtes-vous étudiant ? (o/n) : ").strip().lower()
fidelite_txt = input("Fidélité (en années) : ").strip()

try:
    fidelite = int(fidelite_txt)
except ValueError:
    print("Erreur : Les années de fidélité doivent être un chiffre.")
    exit(1)

reduction = 0.0


if statut == "o":
    reduction += prix_initial * 0.10


if fidelite >= 5:
    reduction += prix_initial * 0.15


if prix_initial > 100:
    reduction += 5.0


Petite sécurité : on ne veut pas que le prix devienne négatif !
if prix_final < 0:
    prix_final = 0.0

print("-" * 30)
print(f"Total des réductions : {reduction:.2f} €")
print(f"Prix à payer : {prix_final:.2f} €")
print("-" * 30)
