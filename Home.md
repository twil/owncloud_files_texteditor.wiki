Base Instructions
=================

https://github.com/twil/owncloud_files_sharing/wiki

Nginx Tweaks
============

Perl subs are a little bit different. Check the `$memd->get("filesalt_tmp_$path");` part.

```nginx
perl_require URI.pm;
perl_require URI/QueryParam.pm;
perl_require Digest/MD5.pm;
perl_require Cache/Memcached.pm;
perl_require File/Basename.pm;

# Check Referer for a secret URL
perl_set $secure_referer_ok '
sub {
    my $r = shift;

    my $host = $r->header_in("Host");
    if($host ne "www.drive.gocream.com") {
        return "";
    }

    my $referer = $r->header_in("Referer");
    if(!$referer) {
        return "";
    }

    my $requested_uri = URI->new($r->uri);
    my $requested_path = $requested_uri->path;

    my $uri = URI->new($referer);
    my $md5 = $uri->query_param("md5");
    my $expires = $uri->query_param("expires");
    my $path = $uri->path;

    # check that requested file is in the same dir as Referer
    my ($f_name, $base_dir, $suffix) = File::Basename::fileparse($path);
    if(index($requested_path, $base_dir) != 0) {
        return "";
    }

    # get files secret salt - needed to turn access on and off
    my $memd = new Cache::Memcached {
        "servers" => ["127.0.0.1:11211"],
        "debug" => 0,
    };
    my $secret_salt = $memd->get("filesalt_$path");
    if(!$secret_salt) {
        $secret_salt = $memd->get("filesalt_tmp_$path");
    }
    if(!$secret_salt) {
        return "";
    }

    my $ctx = Digest::MD5->new;
    $ctx->add("$expires$path$secret_salt some-salt");
    my $md5_calculated = $ctx->b64digest;
    $md5_calculated =~ s/\+/-/g;
    $md5_calculated =~ s#/#_#g;
    $md5_calculated =~ s/=//g;

    my $res = $md5 eq $md5_calculated ? "ok" : "";
    return $res;
}
';


# Set $secret_salt variable based on a path
perl_set $secret_salt '
sub {
    my $r = shift;

    my $host = $r->header_in("Host");
    if($host ne "www.drive.gocream.com") {
        return "";
    }

    my $uri = URI->new($r->uri);
    my $path = $uri->path;

    my $memd = new Cache::Memcached {
        "servers" => ["127.0.0.1:11211"],
        "debug" => 0,
    };
    my $secret_salt = $memd->get("filesalt_$path");
    if(!$secret_salt) {
        $secret_salt = $memd->get("filesalt_tmp_$path");
    }
    if(!$secret_salt) {
        $secret_salt = "";
    }
    return $secret_salt;
}
';
```
