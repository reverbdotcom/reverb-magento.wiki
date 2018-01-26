Launch an AWS instance running [Bitnami Magento 1.7](https://bitnami.com/download/files/stacks/magento/1.7.0.2-1/bitnami-magento-1.7.0.2-1-linux-installer.run)

ssh -i ~/.ssh/yourkey bitnami@url
cd ~/apps/magento/htdocs

## To update the magento plugin use:

modman update reverb-magento

## To completely remove and reinstall

modman remove reverb-magento
modman clone https://github.com/reverbdotcom/reverb-magento

## To install a specific branch, remove it and then

modman clone https://github.com/reverbdotcom/reverb-magento --branch longer-order-sync
