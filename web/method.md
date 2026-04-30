# Web Methodology

# Enumeration

## Technologie Stack

```
whatweb -u <url>
```

Check Wappalyzer


## Directory Enumeration

**Scan for Quickhits**

```
feroxbuster --url <URL> -w /usr/share/wordlists/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -o dir-enum
```

**Scan with Dirb Wordlist**

```
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u <URL> -H "Host: FUZZ.<DOMAIN>" -fs <SIZE>
```

```
feroxbuster --url <DOMAIN>-w /usr/share/wordlists/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -o dir-enum
```

**VHost Fuzzing**

```
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u <DOMAIN> -H "Host: FUZZ.<DOMAIN>" -fs 22420
```
 
Search for:

- `/.git/` Folder 
- `.htaccess` 
- `.htpasswd`
- `robots.txt`
- `.well-known`
- `crossdomain.xml`
- `sitemap.xml` 


# Reflected Values

