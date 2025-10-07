import random
import time

def warning():
	print("WARNING")
	print("This game simulates deadly children's games.")
	print("Themes include betrayal, murder, drugs, vices, and other mature themes.")
	print("Proceed? (yes/no): ", end=" ")

def intro():
	print("--- SQUID GAME SIMULATION ---")
	print("You are Player 456: Seoung Gi-hun. Deep in debt, divorced, or desparate.")
	print("Lose a game? You're elmininated-FOREVER")
	print("Win? Escape the cycle of poverty... or become the monster you've sworn to destroy.")
	print("There are vibrant playgrounds hide masked guards (Circle, Triangle, Square.")
	print("Front Man watches. 살다 or die.")
	
def red_light_green_light():
	print("\nGAME 1: RED LIGHT, GREEN LIGHT")
	print("Doll turns. Move on GREEN, freeze on RED. Guards shoot movers if they go past red.")
	print("Text twist: Guest 'move' or 'stop' 5 rounds. 70% accuracy to survive.")
	score = 0
	for _ in range(5):
		time.sleep(1)
		signal = random.choice(['GREEN', 'RED])
		guess = input("Signal flashes! (move/stop): ").lower()
		if (signal == 'GREEN' and guess == 'move') or (signal == 'RED' and guess 'STOP'):
			score += 1
			print("Safe!")
		else:
			print("ELIMINATED! (You moved on Red.")
			return false
		print(f"Survived! Score: {score}/5)
		return True
		
def dalonga_candy():
	print("--- GAME 2: DALONGA CANDY ---")
	print("Carve shape from brittle sugar withut breaking. Knife provided.")
	shapes = ['circle', 'triangle', 'star', 'umbrella']
	shape = random.choice(shapes)
	print(f"Your shape: {shape.upper()}. Needle or lick? Focus!")
	print("Choose method: 1=Needle (precise, risky, 2=Lick (slow, steady)")
	method = int(input("Choice (1/2): "))
	sucess = random.random() < (0.8 if method == 2 else 0.6)
	if sucess:
		print("Perfect carve. You pass.")
		return True
	else:
		print("Cracked! Eliminated")
		return False
		
def marbles():
	print("\n GAME 3: MARBLES")
	print("Paired with a 'friend' (AI). Betrayal looms-trust or trick?")
	print("Play 3 rounds: Odd/even guess on marbles drawn.")
	wins = 0
	for _ in range(3):
		ai_choice = random.choice(['odd','even'])
		guess = input("Your turn: odd or even? ").lower()
		if guess == ai_choice:
			print("TIE! Rematch.")
		else: 
			wins += 1
			print("Win round!")
	if wins >= 2:
		print("You take the marbles. Survivor.")
		return True
	else:
		print("Lost. 'Friend' betrays you. ELIMINATED.")
		return False

def end_game():
	print("\n--- VICTORY? ---")
	print("You survived the games... but at what cost?")
	print("Next you will play games on the next season. How would you reflect yourself after playing these games.")
	print("POV: You have changed, did you? Remember the flashback that you played these games.")
	print("Game over. Reflect: Would you rather play for 45.6B won as a prize?")
	

if __name__ == "__main__":
	if not warning():
		print("Wise choice. Stay safe.")
		exit()
	intro()
	alive = true
	if red_light_green_light():
		if dalgona_candy():
			if marbles():
				end_game()
			else:
				alive = False
		else:
			alive = False
	else:
		alive = False
	
	if not alive:
		print("\nELIMINATED. The piggy bank grows... without you.")
		print("In Squid Game. 455 fall. Greed devours the desperate.")
		
		
		
			
		
	
	
	
	
	
	
	
