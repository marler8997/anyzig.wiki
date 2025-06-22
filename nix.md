```nix
let
  pkgs = import (fetchTarball {
    url = "https://github.com/NixOS/nixpkgs/archive/refs/heads/nixos-25.05.tar.gz";
    sha256 = "sha256:1q0m25p83mk0zz42yyi0avyvm77x09ydgrlkkfpzwf22ghb27yfy";
  }) { };
in

pkgs.stdenv.mkDerivation rec {
  pname = "anyzig";
  version = "2025_06_07";

  src = pkgs.fetchFromGitHub {
    owner = "marler8997";
    repo = "anyzig";
    rev = "v2025_06_07";
    sha256 = "0iy89iax18v9vd8s0dbh98mgaj69kkzvgmwd2m2fmf3cgw18hm71";
  };

  zigSource = pkgs.fetchFromGitHub {
    owner = "ziglang";
    repo = "zig";
    rev = "5ad91a646a753cc3eecd8751e61cf458dadd9ac4";
    sha256 = "sha256-VyteIp5ZRt6qNcZR68KmM7CvN2GYf8vj5hP+gHLkuVk=";
  };
  zipcmdlineSource = pkgs.fetchFromGitHub {
    owner = "marler8997";
    repo = "zipcmdline";
    rev = "3dfca786a489d117e4b72ea10ffb4bbd9fc2dd72";
    sha256 = "sha256-dINZbThaMYV7b0J5Qqv8FJ429swMfjafhlJTEA8/XBg=";
  };

  patchPhase = ''
    echo "Patching build.zig.zon to use pre-fetched dependencies..."
    substituteInPlace build.zig.zon \
      --replace-fail '.url = "git+https://github.com/ziglang/zig#5ad91a646a753cc3eecd8751e61cf458dadd9ac4",' \
                '.path = "../..${zigSource}",' \
      --replace-fail '.hash = "zig-0.0.0-Fp4XJDTgLgvQHn6QVvTe6INRdgdAzu43qE4JBXxhn9Ln",' '// hash removed' \
      --replace-fail '.url = "git+https://github.com/marler8997/zipcmdline#3dfca786a489d117e4b72ea10ffb4bbd9fc2dd72",' \
                '.path = "../..${zipcmdlineSource}",' \
      --replace-fail '.hash = "12201a08d7eff7619c8eb8284691a3ff959861b4bdd87216f180ed136672fb4ea26f",' '// hash removed'
  '';

  nativeBuildInputs = [ pkgs.zig_0_14 ];

  buildPhase = ''
    export ZIG_GLOBAL_CACHE_DIR=$(mktemp -d)
    ${pkgs.zig_0_14}/bin/zig build -Doptimize=ReleaseSmall
  '';

  installPhase = ''
    mkdir -p $out/bin
    mv zig-out/bin/zig $out/bin/
    chmod +x $out/bin/zig
  '';

  meta = with pkgs.lib; {
    description = "A universal zig executable that lets you run any version of zig.";
    homepage = "https://github.com/marler8997/anyzig";
    license = licenses.mit;
    mainProgram = "zig";
  };
}
```