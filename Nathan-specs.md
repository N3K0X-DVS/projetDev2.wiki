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

"""
    def review_by_theme(self, theme: Theme) -> List[Card]:
        return theme.get_cards()
"""

"""