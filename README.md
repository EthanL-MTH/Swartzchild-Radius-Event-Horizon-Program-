# Swartzchild-Radius-Event-Horizon-Program-
This is just a fun program I made at home to calculate the Swartzchild radius (the point at which if mass is compressed to it will become a black hole) its entirely useless but a fun thought experiment.

#Constants
GRAVITY_CONSTANT = 6.67430 * 10**-11
SPEED_OF_LIGHT = 299792458

#Function to check if the user is sacrificing people or objects
def isObjectOrPeople(objectOrPeople):
    if objectOrPeople.lower() == "people":
        sacrifice = "people"
        print("-------------------------------------------------------------------------------------------------------------------------------------------------------------")
        quantity = int(input("Input the amount of people that you wish to collapse: "))
        weight = int(input("What is the average mass of the people that are being collapsed: "))
    elif objectOrPeople.lower() == "objects" or "object":
        sacrifice = "object"
        print("-------------------------------------------------------------------------------------------------------------------------------------------------------------")
        quantity = int(input("How many objects are being collapsed: "))
        weight = int(input("What is the average mass of the object(s) that are being collapsed: "))
    return quantity, weight, sacrifice

#Calculates the swartzchild radius
def calculations(quantity, weight):
    mass = quantity * weight
    swartzchildRadius = (2*(GRAVITY_CONSTANT*mass))/(SPEED_OF_LIGHT**2)
    return swartzchildRadius, mass

#The output statements
def output(objectOrPeople, quantity, weight, swartzchildRadius, sacrifice, mass):
    print("-------------------------------------------------------------------------------------------------------------------------------------------------------------")
    print(f"You chose to sacrifice {quantity} {objectOrPeople.lower()} to make a black hole.")
    if sacrifice == "people":
        print(f"Besides the ethical concerns and moral justification of it, the average weight of those poor souls you have to sacrifice is {weight}.")
    elif sacrifice == "object":
        print(f"Thankfully you chose to sacrifice objects, still you want to make a black hole so we will still die, on other notes average weight was {weight}.")
    print(f"The combined mass will be {mass}.")
    print("May whatever being out there rest our souls.")
    print(f"The swartzchild radius you would have to compress them to is {swartzchildRadius} meters.")

#The main program
def main():
    objectOrPeople = str(input("Are you collapsing people or objects: "))
    quantity, weight, sacrifice = isObjectOrPeople(objectOrPeople)
    swartzchildRadius, mass = calculations(quantity, weight)
    output(objectOrPeople, quantity, weight, swartzchildRadius, sacrifice, mass)
    
#Actually starting the program
main()
