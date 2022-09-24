### install svn server

``
yum update

yum install httpd subversion mod_dav_svn

vi /etc/httpd/conf.modules.d/10-subversion.conf

``--(在最後面插入以下文字)--
``Alias /svn /var/www/svn
``<Location /svn>
``DAV svn
``SVNParentPath /var/www/svn/
``AuthType Basic
``AuthName "SVN Repository"
``AuthUserFile /etc/svn-auth-accounts
``Require valid-user
``</Location>

--(在最後面插入以下文字)--
:wq!

htpasswd -cm /etc/svn-auth-accounts svntest
輸入兩遍密碼


mkdir /var/www/svn
cd /var/www/svn
svnadmin create repo
chown apache.apache repo/
chcon -R -t httpd_sys_content_t /var/www/svn/repo/
chcon -R -t httpd_sys_rw_content_t /var/www/svn/repo/

------(防火牆指令失效)------
firewall -cmd --permanent --zone=public --add-service=http
firewall -cmd --permanent --zone=public --add-service=https
firewall -cmd --reload
------(防火牆指令失效)------

systemctl enable httpd.service
systemctl restart httpd.service
 
firefox
http://127.0.0.1/svn/repo
帳號密碼 svntest::svntest

vi /var/www/svn/repo/conf/svnserve.conf
SHIFT + G

anon-access = none
authz-db = authz
:wq!

cd /mnt/
mkdir u6
cd u6
vi (製造一些檔案於此處)....
svn import -m "First SVN Repo" /mnt/u6/ file:///var/www/svn/repo/testrepo
