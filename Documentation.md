# Welcome to the Documentation/Wiki Page.

This will tell you everything about modifying and making it your own.
Just dont use the same name. 

win:Button("Cock",function()  -- "Cock" = Swear word name
    local args = {
        [1] = "\209\129\208\190\209\129\208\186",
        [2] = "All"
    }
    
    game:GetService("ReplicatedStorage"):WaitForChild("DefaultChatSystemChatEvents"):WaitForChild("SayMessageRequest"):FireServer(unpack(args))    
  print("Dirty Word Said!") -- Check if it succesfully runned the script.
end)
Heres an example Swear word. all of the /201/522 is Ukranian letters. the main language used for the bypasses.

