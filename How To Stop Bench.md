### You can stop Bench by using this cammand

    sudo lsof -t -i tcp:8000 -s tcp:listen | sudo xargs kill

this will kill the proccess of the bench on the port 8000

if you wanted to run your site again use:
    bench start