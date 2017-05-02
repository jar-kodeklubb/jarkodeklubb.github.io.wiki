````
On press A:  
lysstyrke = input.lyssensor / 10  
for y = 0 to 4  
 for x = 0 to 4  
   if (lysstyrke >= 0)  
     plot(x,y)  
   else  
     unplot(x,y)  
   lysstyrke = lysstyrke - 1  
````

