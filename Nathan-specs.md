    def add_known_card(self, card: Card):
        self.known_cards.append(card)
"""
ajoute une carte à la liste de carte connue
PRE : card est une instance de classe card 
POST : card est push dans la liste known_cards

"""
    def add_unknown_card(self, card: Card):
        self.unknown_cards.append(card)
"""
ajoute une carte à la liste de carte inconnue
PRE : card est une instance de classe card 
POST : card est push dans la liste unknown_cards
"""
    def propose_challenge(self):
        print("Proposer un défi basé sur les cartes")
"""
propose un défi à l'utilisateur (pas encore mis en place)
PRE : pas de paramètre 
POST : ne renvoie rien mais affiche le texte Proposer un défi basé sur les cartes
"""
    def review_by_theme(self, theme: Theme) -> List[Card]:
        return theme.get_cards()
"""
récupère toutes les cartes associées à un thème donné
PRE : `theme` doit être un objet de type `Theme` 
    le theme doit être initialisé et peut être une listre vide ( on regardera si theme est dans les themes connus

POST : la méthode retourne une liste d'instances `Card` associés à ce thème qui peut être vide
"""