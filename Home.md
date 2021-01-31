Welcome to the pharo-fosdem-content wiki!
Get to work the site in a local machine for testing


```
git clone https://github.com/FOSDEM/stands-website.git
cd stands-website/content/stands
git clone git@github.com:pharo-divulgation/pharo-fosdem-content.git pharo
cd ../../static/stands
git clone git@github.com:pharo-divulgation/pharo-fosdem-static.git pharo

brew install hugo

cd ../.. # go back to stands-website
hugo server -D

```