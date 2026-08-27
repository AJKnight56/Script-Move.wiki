#!/bin/bash

#Variables ALL IN PROGRESS
PALOALTO="10.10.50.254"
ESXI="10.10.50.10"
VM="10.10.100.8"

if ! ping -c 1 -W 2 10.10.50.254;then     #Checks PaloAlto External
    curl -L --request POST \              #API to message in Webex
    --url https://api-usgov.webex.com/v1/messages \
    --header 'Authorization: Bearer     OWZiZDQ5MzYtOGZjOS00MDdjLTk3OTEtMDc4YjZmMzJiNzc2ZDE3NzczMmUtMTEw_FC82_8c311319-67cc-4347-aa08-4fb6ec181855' \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json' \
    --data '{
        "roomId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWdvdi13ZXN0LTFfYTEvUk9PTS82MTJjMTUzMC1hMTg0LTExZjEtYjgwOS1iZGJlNjUxODlmMjc",
        "markdown": "Palo Alto is down, This is going to be a terrible night..."}'

elif ! ping -c 1 -W 2 10.10.50.10;then     #Checks ESXI
    curl -L --request POST \               #API to message in Webex
    --url https://api-usgov.webex.com/v1/messages \
    --header 'Authorization: Bearer     OWZiZDQ5MzYtOGZjOS00MDdjLTk3OTEtMDc4YjZmMzJiNzc2ZDE3NzczMmUtMTEw_FC82_8c311319-67cc-4347-aa08-4fb6ec181855' \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json' \
    --data '{
        "roomId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWdvdi13ZXN0LTFfYTEvUk9PTS82MTJjMTUzMC1hMTg0LTExZjEtYjgwOS1iZGJlNjUxODlmMjc",
        "markdown": "ESXI Blade 2 is down, Palo Alto is up"}'

elif ! ping -c 1 -W 2 10.10.100.8;then     #Checks HvyFwdr VM
    curl -L --request POST \               #API to message in Webex
    --url https://api-usgov.webex.com/v1/messages \
    --header 'Authorization: Bearer     OWZiZDQ5MzYtOGZjOS00MDdjLTk3OTEtMDc4YjZmMzJiNzc2ZDE3NzczMmUtMTEw_FC82_8c311319-67cc-4347-aa08-4fb6ec181855' \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json' \
    --data '{
        "roomId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWdvdi13ZXN0LTFfYTEvUk9PTS82MTJjMTUzMC1hMTg0LTExZjEtYjgwOS1iZGJlNjUxODlmMjc",
        "markdown": "VM for heavy forwarder is down, ESXI Blade 2 is up"}'

elif ! nc -zv 10.10.100.8 8000;then    #Checks Splunkd Service
    curl -L --request POST \           #API to message in Webex
    --url https://api-usgov.webex.com/v1/messages \
    --header 'Authorization: Bearer     OWZiZDQ5MzYtOGZjOS00MDdjLTk3OTEtMDc4YjZmMzJiNzc2ZDE3NzczMmUtMTEw_FC82_8c311319-67cc-4347-aa08-4fb6ec181855' \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json' \
    --data '{
        "roomId": "Y2lzY29zcGFyazovL3VybjpURUFNOnVzLWdvdi13ZXN0LTFfYTEvUk9PTS82MTJjMTUzMC1hMTg0LTExZjEtYjgwOS1iZGJlNjUxODlmMjc",
        "markdown": "Splunkd service is down on heavy forwarder, VM is up"}'
fi

#The goal of this script is to run from a utilities/scripts vm hosted from the 8th Comm DCO-IDM SOC in FC 364, it is meant to be ran from a cronjob at a sub hour interval, it is meant to not bother us if everything is all in good order, but if something is down, it will alert us utilizing webex api calls and a bot called Splunkinator9000@webex.bot in the Splunk Automated Messaging space on webex, this can be changed by altering the roomId of the --data options under the curl commands. What is said can also be changed by editing the markdown of the --data options under the curl commands. The bot that is sending it can be changed by changing the long string in 'Authorization: Bearer <CHANGE ME>'. Made by LCpl Knight, Anthony