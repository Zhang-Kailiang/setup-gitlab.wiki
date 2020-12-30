#
# 通过 docker 搭建自用的 gitlab 服务

[Docker 搭建 gitlab 環境](https://www.jianshu.com/p/8d8e6b45a514)

docker run -dit -h KL-gitlab -p 2022:22 -p 8081:8081 -p 443:443 -p 6688:6688 \

--volume /srv/gitlab/config:/etc/gitlab \

--volume /srv/gitlab/logs:/var/log/gitlab \

--volume /srv/gitlab/data:/var/opt/gitlab \

--volume /srv/gitlab/logs/reconfigure:/var/log/gitlab/reconfigure \

-e "TZ=Asia/Shanghai" \

--restart always --name KL-GitLab gitlab/gitlab-ce:latest



[https://www.jianshu.com/p/d9d10b6fa680](#)

[https://www.jianshu.com/p/fab407ddfed0](#)