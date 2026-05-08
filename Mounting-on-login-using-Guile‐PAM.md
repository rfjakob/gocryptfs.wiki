This solution is conceptually similar to [mounting via `pam_mount`](https://github.com/rfjakob/gocryptfs/wiki/Mounting-on-login-using-pam_mount) but offers more flexibility.  It does not require the FUSE option `allow_other`.  That option is required with `pam_mount` because the mount runs as the `root` user.  Here, the mount takes place as the user logging in.

Since [GNU Guile](https://www.gnu.org/software/guile/) is a full programming language, it's possible to bump the limits for open files at the same time.  It groups things logically, which can be nice.

[Guile-PAM](https://codeberg.org/lechner/guile-pam) comes with a [Texinfo manual](https://juix.org/manuals/guile-pam.html).  It includes [this example](https://juix.org/manuals/guile-pam.html#Mount-as-User) on how to mount a Gocryptfs volume:

```
;;;  Copyright © 2022-2024 Felix Lechner
;;;
;;;  This program is free software: you can redistribute it and/or modify
;;;  it under the terms of the GNU General Public License as published by
;;;  the Free Software Foundation, either version 3 of the License, or
;;;  (at your option) any later version.
;;;
;;;  This program is distributed in the hope that it will be useful,
;;;  but WITHOUT ANY WARRANTY; without even the implied warranty of
;;;  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
;;;  GNU General Public License for more details.
;;;
;;;  You should have received a copy of the GNU General Public License
;;;  along with this program.  If not, see <https://www.gnu.org/licenses/>.

(use-modules (ice-9 format)
             (ice-9 popen)
             (pam stack)
             (srfi srfi-1)
             (rnrs io ports))

(define (feed-string str executable . args)
  (let* ((port (apply open-pipe* OPEN_WRITE executable args)))
    (format port "~a~%" str)
    (status:exit-val (close-pipe port))))

(define (already-mounted? folder)
  (let* ((all-mounts (call-with-input-file "/proc/mounts"
                       (lambda (port)
                         (get-string-all port))))
         (lines (string-split all-mounts #\newline)))
    (any (lambda (line)
           (if (string-null? line)
               #f
               (let* ((pieces (string-split line #\space))
                      (mount-point (cadr pieces)))
                 (string=? folder mount-point))))
         lines)))

(define (mount-home-gocryptfs action handle flags options)
  (let* ((cleartext-folder "/home/user"))
    (case action
      ((pam_sm_open_session)
       ;; ideally, we would count sessions instead
       (if (already-mounted? cleartext-folder)
           'PAM_SUCCESS
           (let* ((token (car options)))
             (if token
                 (let* ((exit-val (feed-string token
                                               "/usr/bin/gocryptfs"
                                               "/path/to/ciphertext/folder"
                                               cleartext-folder)))
                   (if (eqv? 0 exit-val)
                       'PAM_SUCCESS
                       'PAM_SESSION_ERR))
                 'PAM_AUTHINFO_UNAVAIL))))
      (else
       'PAM_SUCCESS))))

(lambda (action handle flags options)
  (stack action handle flags
         (list
          (gate required mount-home-gocryptfs
                #:options options))))
```
